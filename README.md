# Tuto : backup / restore de VM avec `vmkfstools` (ESXi 6.5, disque USB)

Variable : `VM` = nom de la VM. Les points *(non vérifié)* viennent de connaissances générales, pas de l'historique du nœud. Tester d'abord sur une petite VM.

## 0. Préparer le disque USB (n'importe quel modèle)

### 0.0 Brancher et identifier le disque

```sh
# 1. Avant de brancher : état de référence
ls -l /dev/disks > /tmp/disks_before.txt

# 2. Brancher le disque (alim externe si besoin), attendre ~10-30 s
lsusb                                  # le disque doit apparaître
dmesg | grep -i usb | tail -20

# 3. Libérer l'USB pour l'hôte (sinon réservé au passthrough VM)
/etc/init.d/usbarbitrator stop
chkconfig usbarbitrator off            # (non vérifié) persistant

# 4. Rescan, puis comparer avec l'état d'avant
esxcli storage core adapter rescan --all
ls -l /dev/disks > /tmp/disks_after.txt
diff /tmp/disks_before.txt /tmp/disks_after.txt   # la ligne nouvelle = le disque
```

Si `diff` ne suffit pas :

```sh
esxcli storage core device list | grep -i -B2 -A12 "usb"
esxcli storage filesystem list         # datastore déjà existant ?
```

Définir la variable avec le nom trouvé (`t10.…` ou `mpx.…`), sans la partition `:1` :

```sh
DISK=/dev/disks/<nom_trouvé>
partedUtil getptbl $DISK
```

Contrôle de sécurité avant toute écriture : la taille (`esxcli storage core device list -d <nom>`) doit correspondre au disque branché. Ne pas confondre avec un disque interne ou un LUN SAN (`naa.…`).

**Troubleshooting**

| Symptôme | Piste |
|---|---|
| `lsusb` ne montre rien | Changer de port (direct, sans hub), de câble, vérifier l'alimentation, tester sur un PC. |
| `lsusb` OK, rien de nouveau dans `/dev/disks` | `/etc/init.d/usbarbitrator status` puis `stop`, attendre 30-60 s, `rescan --all`. |
| Il apparaissait avant, plus maintenant | Reboot : `usbarbitrator` a redémarré, refaire l'étape 3. |
| Disque vu, pas de datastore | `partedUtil getptbl $DISK` : vide ou autre format (NTFS/exFAT/ext4) → formater (0.1). Partition VMFS présente → `esxcli storage vmfs snapshot list` puis `esxcli storage vmfs snapshot mount -l <label>`. |
| État du device | `esxcli storage core device list -d <nom>` (`Status: on`, `Is Offline: false`). |
| Déconnexions pendant un clone | `tail -f /var/log/vmkernel.log` : erreurs USB/APD/timeout → câble, port, alim. |
| Toujours rien | `esxcli system module list \| grep -E "usb\|uas"`, puis reboot de l'hôte. |
| Disque en veille / lecture seule | Désactiver la veille du boîtier, essayer un autre port. |

### 0.1 Formater en VMFS (une seule fois, détruit tout)

Seulement après avoir confirmé `$DISK`.

```sh
partedUtil mklabel $DISK gpt
partedUtil getUsableSectors $DISK      # → début / fin
partedUtil setptbl $DISK gpt "1 2048 <FIN> AA31E02A400F11DB9590000C2911D1B8 0"
vmkfstools -C vmfs5 -S MyUSB ${DISK}:1 # MyUSB = nom du datastore, au choix
esxcli storage filesystem list
```

Si `setptbl` ou `vmkfstools -C` refuse (partition résiduelle) :

```sh
dd if=/dev/zero of=$DISK bs=512 count=2048   # destructif
```

puis recommencer. La suite utilise `MyUSB` : adapter si un autre label est choisi.

## 1. Backup

VM éteinte, sans snapshot.

```sh
VM=MPT-Proxy-Slave
SRC=/vmfs/volumes/shared_storageCL2/$VM
DST=/vmfs/volumes/MyUSB/$VM
mkdir -p $DST
```

### 1.1 Disque (descripteur `.vmdk`, jamais le `-flat`)

En direct :

```sh
time vmkfstools -i $SRC/$VM.vmdk $DST/$VM-BACKUP.vmdk -d thin
```

Ou en tâche de fond avec `nohup` (survit à la fermeture SSH, sortie dans un log) :

```sh
nohup sh -c "time vmkfstools -i $SRC/$VM.vmdk $DST/$VM-BACKUP.vmdk -d thin" \
  > /tmp/backup_$VM.log 2>&1 &
echo $!                                # PID
```

Suivi :

```sh
tail -f /tmp/backup_$VM.log
ps | grep vmkfstools
ls -lh $DST
tail -f /var/log/vmkernel.log
```

Fin attendue : `Clone: 100% done.` dans le log. Arrêt : `kill <PID>` puis `vmkfstools -U $DST/$VM-BACKUP.vmdk`.

Notes : `/tmp` est en RAM (perdu au reboot) ; `nohup` non vérifié sur 6.5 (sinon `sh -c "..." > log 2>&1 &`, ou garder la session SSH ouverte ; pas de `screen`/`tmux` sur ESXi).

### 1.2 Config

```sh
cd $SRC
tar -czvf $DST/$VM.tar.gz *.vmx *.vmxf *.vmsd *.nvram *.log
```

### 1.3 Vérifier le backup (obligatoire)

```sh
cd $DST
sha256sum $VM.tar.gz > $VM.tar.gz.sha256     # md5sum si absent
tar -tzf $VM.tar.gz > /dev/null && echo "ARCHIVE OK"

vmkfstools -x check $DST/$VM-BACKUP.vmdk     # attendu : Disk is consistent.
ls -lh $DST/$VM-BACKUP-flat.vmdk             # taille apparente = source
du -h  $DST/$VM-BACKUP-flat.vmdk             # taille réelle (thin)
```

Échec : refaire le backup.

## 2. Restore (sur l'autre hôte)

```sh
# 2.1 Rendre l'USB visible (voir 0.0 si problème)
/etc/init.d/usbarbitrator stop
esxcli storage core adapter rescan --all
ls /vmfs/volumes/                      # MyUSB doit apparaître

# 2.2 Dossier cible (AVANT le clone)
VM=MPT-Proxy-Slave
BK=/vmfs/volumes/MyUSB/$VM
DST=/vmfs/volumes/DS_TCC1/$VM
mkdir $DST
```

### 2.3 Disque

En direct :

```sh
time vmkfstools -i $BK/$VM-BACKUP.vmdk $DST/$VM.vmdk -d thin
```

Ou avec `nohup` :

```sh
nohup sh -c "time vmkfstools -i $BK/$VM-BACKUP.vmdk $DST/$VM.vmdk -d thin" \
  > /tmp/restore_$VM.log 2>&1 &
tail -f /tmp/restore_$VM.log
```

### 2.4 Config

```sh
cd $DST
cp $BK/$VM.tar.gz $BK/$VM.tar.gz.sha256 .
```

### 2.5 Vérifier avant d'utiliser

```sh
cd $DST
sha256sum -c $VM.tar.gz.sha256         # attendu : OK (sinon recopier)
tar -xzvf $VM.tar.gz
rm $VM.tar.gz $VM.tar.gz.sha256

vmkfstools -x check $DST/$VM.vmdk      # attendu : Disk is consistent.
du -h $DST/$VM-flat.vmdk
```

Si `sha256sum -c` ne fonctionne pas : comparer à l'œil `sha256sum $VM.tar.gz` et `cat $VM.tar.gz.sha256`.

## 3. Enregistrer et démarrer

```sh
grep -i "fileName\|networkName\|virtualHW" $DST/$VM.vmx
vim-cmd solo/registervm $DST/$VM.vmx   # ou UI : Register VM
vim-cmd vmsvc/getallvms
```

Dans le `.vmx` : `scsi0:0.fileName` = vmdk restauré, `ethernet0.networkName` existant sur la cible, `virtualHW.version` supportée, chemins absolus (ISO, disques secondaires).

Premier démarrage : **« I copied it »** si l'original reste actif, sinon **« I moved it »**.

## 4. Routine résumée

1. Brancher le disque (0.0)
2. Éteindre la VM
3. Backup (1.1, 1.2)
4. **Vérifier le backup (1.3)**
5. Restore (2.1 à 2.4)
6. **Vérifier le restore (2.5)**
7. Enregistrer / démarrer (3)
8. Valider (démarrage, réseau, applis), puis nettoyer

## 5. Pièges

- Chemin complet `.vmdk` en destination, dossier existant et identique à celui visé.
- Vérifier le nom du vmdk de backup (`*-BACKUP.vmdk` vs `MS.vmdk`).
- `echo` devant `time vmkfstools` n'exécute rien.
- `mount -t ext3` ne fonctionne pas sur ESXi.
- Plusieurs sessions SSH : noter ce qui tourne où.
- Vérifier `pwd` avant tout `rm -rf`.

## 6. Options

| Besoin | Option |
|---|---|
| Format | `-d thin` / `zeroedthick` / `eagerzeroedthick` |
| Découpé en 2 Go | `-d 2gbsparse` |
| Réparer un vmdk (sur copie) | `vmkfstools -x repair` *(non vérifié)* |
| Alternative portable | `ovftool` → OVF/OVA *(non testé sur 6.5)* |
