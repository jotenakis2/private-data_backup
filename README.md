# private-data_backup

Sauvegarde et restauration de données privées vers un stockage dédié (NAS,
disque externe), par profils déclarés dans un fichier de configuration.

- archives `tar.gz` **atomiques** (`.part` → vérification → renommage) et
  horodatées dans le nom ;
- vérification d'intégrité avant toute restauration (repli sur la version
  précédente si la plus récente est corrompue) ;
- **instantané** de l'état courant avant écrasement + fichiers remplacés
  conservés en `*.pre-restore-<date>` ;
- chiffrement optionnel avec `age` (clé `age1…` ou clé SSH publique) ;
- rétention configurable, purge des profils retirés de la configuration ;
- journaux horodatés détaillés (option : liste des fichiers) ;
- interface texte (TUI) à base de [`gum`](https://github.com/charmbracelet/gum).

## Installation

```sh
make check      # syntaxe + shellcheck + validation de la configuration
make install    # scripts dans ~/.local/bin, configuration dans ~/.config/private-data_backup/config,
                # page de manuel dans ~/.local/share/man/man1
```

Variables utiles : `PREFIX`, `BINDIR`, `XDG_CONFIG_HOME`, `CONFDIR`,
`DESTDIR` (empaquetage), `FORCE=1` (remplacer la configuration),
`PURGE=1` (retirer aussi la configuration à la désinstallation).

```sh
make install PREFIX=/usr/local
make uninstall
```

La configuration existante n'est **jamais** écrasée par `make install` :
utiliser `make reinstall` pour la remplacer explicitement.

## Documentation

```sh
man private-data_backup
private-data_backup.sh -h
```

## Utilisation

```sh
private-data_backup.sh backup  [PROFIL...] [--dry-run] [--no-verify]
private-data_backup.sh restore [PROFIL]    [--yes] [--dry-run] [--snapshot|--no-snapshot]
private-data_backup.sh rollback [PROFIL]   [--yes] [--dry-run]
private-data_backup.sh delete_old [--keep N] [--orphans|--purge-orphans] [--dry-run] [--yes]
private-data_backup.sh show | list [PROFIL]
private-data_backup.sh verify FICHIER
private-data_backup.sh delete-archive FICHIER... [--yes] [--dry-run]
private-data_backup.sh encrypt-archives [PROFIL...] [--dry-run] [--yes]
private-data_backup.sh adopt-orphans [PROFIL...] [--dry-run] [--yes]
private-data_backup.sh timer-add PROFIL quotidien HH:MM [--extinction]
private-data_backup.sh timer-add PROFIL hebdomadaire JOUR HH:MM [--extinction]
private-data_backup.sh timer-remove PROFIL
private-data_backup.sh timer-list [--porcelain]
private-data_backup.sh timer-run PROFIL
private-data_backup.sh timer-sync
private-data_backup.sh timer-shutdown-enable
private-data_backup.sh timer-shutdown-disable
private-data_backup.sh backup-pending [--shutdown|--session-end]
private-data_backup.sh timer-linger
private-data_backup.sh profile-add NOM DOSSIER [BINAIRE] [EXCLUSIONS]
private-data_backup.sh profile-remove NOM
private-data_backup.sh config-set CLE=VALEUR...
private-data_backup.sh config-path | config-check
private-data_backup.sh --delete-logs [--dry-run] [--yes]
private-data_backup.sh help | --version
```

Interface texte :

```sh
private-data_backup-tui.sh      # Sauvegarder / Restaurer / Archives / Profils / Planification / Configuration / Aide
```

Dans l'écran **Sauvegarder**, `Entrée` lance directement la sauvegarde du profil
surligné. Pour en sauvegarder plusieurs, choisir « Cocher plusieurs profils… »,
cocher avec `x` puis valider avec `Entrée`.

Codes de sortie : `0` succès, `1` échec, `2` usage ou configuration invalide, `3` opération annulée.

## Sauvegardes automatiques

Un timer systemd **utilisateur** par profil (aucun root) :

```sh
private-data_backup.sh timer-add DOCUMENTS quotidien 18:30
private-data_backup.sh timer-add IMAGES hebdomadaire dimanche 03:00
private-data_backup.sh timer-list
private-data_backup.sh timer-run DOCUMENTS     # lancer maintenant
private-data_backup.sh timer-remove DOCUMENTS  # retirer la planification
```

Les unités sont écrites dans `~/.config/systemd/user/`
(`private-data_backup@.service` et `private-data_backup@PROFIL.timer`), puis
activées avec `systemctl --user enable --now`. Le service utilise le chemin
absolu du script et le fichier de configuration chargé.

Sans session ouverte, les timers ne tournent pas. Pour les exécuter en
continu, activer le linger (une fois, en root) :

```sh
private-data_backup.sh timer-linger
```

`timer-list` affiche la fréquence, la prochaine exécution, l'état, le dernier
résultat et rappelle l'état du linger. La TUI expose les mêmes actions dans
l'écran **Planification**, y compris le mode extinction.

Les services planifiés activent le **mode strict** : un profil ignoré
(application surveillée encore ouverte, source absente) compte comme un échec.
Le service sort alors en code 1, `timer-list` affiche `exit-code` et
`systemctl --user --failed` le signale — une sauvegarde non faite n'est plus
silencieuse. Les exécutions manuelles gardent le comportement souple
(profil ignoré, code 0).

Au démarrage, un timer en rattrapage (`Persistent=true`) peut se déclencher
avant que le réseau et le montage du NAS soient prêts : le service planifié
attend jusqu'à 2 minutes que le NAS soit monté avant d'abandonner. Passé ce
délai, l'échec reste visible en mode strict.

`timer-sync` régénère le service partagé (chemin absolu du script, fichier de
configuration, attente du verrou, attente du NAS au démarrage, mode strict)
sans modifier les planifications. À lancer après une mise à jour de l'outil ;
`timer-list` le rappelle si le service est obsolète.

### Mode extinction (par planification)

Chaque planification peut choisir quoi faire si l'application surveillée est
encore ouverte à l'heure prévue :

```sh
private-data_backup.sh timer-add BRAVE quotidien 18:30 --extinction
private-data_backup.sh timer-add BRAVE quotidien 18:30 --no-extinction
```

Avec `--extinction` :

1. la sauvegarde planifiée est **reportée** (fichier d'attente dans
   `~/.local/state/private-data_backup/pending/`) ; signalée dans le journal du service (`sauvegarde reportée à l'extinction : PROFIL (raison)`) et par notification bureau ; le service planifié sort alors en code 0 (un report n'est pas un échec) ;
2. deux services installés une fois avec
   `private-data_backup.sh timer-shutdown-enable` : un service utilisateur
   (`backup-pending --session-end`) à la fin de la session graphique
   (déconnexion), un service système (root via pkexec,
   `backup-pending --shutdown`) à l'extinction et au redémarrage ;
3. s'il reste ouverte, l'application est attendue (jusqu'à sa fermeture,
   sans limite) ; la sauvegarde est ensuite réalisée avec le mode strict ;
4. en cas de succès l'attente est levée ; sinon elle est conservée pour la
   prochaine extinction.

Le service système tourne en tant qu'utilisateur (`User=`) et reste armé
pendant la session : à l'extinction, son exécution vient **après** la fermeture
de la session (donc après la fermeture des applications) mais **avant** l'arrêt
du NAS et du réseau (`Before=user@.service`, `After=network.target` et le
montage NFS) : le montage NFS et la connexion sont donc encore disponibles. Si
le NAS n'est pas monté au moment de l'extinction, la sauvegarde est abandonnée
et l'attente conservée pour la prochaine extinction. Il est borné par
`TimeoutStopSec=180` (3 min) : NAS muet ou transfert bloqué, systemd arrête la
sauvegarde et l'extinction continue. Un service d'extinction installé par une
version antérieure est signalé comme obsolète par `timer-list` :
`timer-shutdown-enable` le réinstalle et l'arme.
Quand une sauvegarde est en attente à l'extinction, le splash Plymouth (le logo
Omarchy) n'est pas lancé : l'extinction reste sur la console, en mode texte, et
affiche « extinction prolongée : sauvegarde en attente, merci de patienter » puis
la progression de la sauvegarde. Cela passe par des conditions systemd posées
dans `/etc/systemd/system/plymouth-{poweroff,reboot,halt,kexec}.service.d/` ;
sans attente, le passage de relais habituel vers Plymouth est inchangé.
`timer-shutdown-enable` les installe, `timer-shutdown-disable` les retire, et
`timer-list` signale une installation qui ne les a pas encore.
Le service de session utilise `PartOf=graphical-session.target` et exécute
`backup-pending --session-end`, qui ne fait rien si un arrêt système est déjà en
cours. Sans cette garde, la sauvegarde serait tuée par la limite d'arrêt de 5 s
qu'Omarchy applique à `user@.service`, en pleine écriture NFS, laissant `/home`
et le NAS occupés et bloquant l'extinction. Au logout, la sauvegarde s'exécute
normalement (linger maintient le gestionnaire utilisateur).
`timer-list` affiche les colonnes `PROCHAINE EXÉCUTION`, `EXTINCTION`
(`oui`/`non`) et `DERNIER RÉSULTAT`, les profils en attente et l'état des
services. La TUI ajoute `DERNIER SUCCÈS` (date de la dernière archive réussie
du profil), placée juste après la prochaine exécution. Sans le mode, le comportement reste inchangé (profil ignoré,
prochaine échéance).

```sh
private-data_backup.sh timer-shutdown-disable   # retirer le service (root)
private-data_backup.sh backup-pending           # tenter tout de suite
```

## Configuration

Fichier bash, chargé dans cet ordre :

1. `--config FICHIER`
2. `$PRIVATE_BACKUP_CONFIG`
3. `private-data_backup.conf` à côté du script (liens résolus)
4. `${XDG_CONFIG_HOME:-$HOME/.config}/private-data_backup/config`

Le fichier livré (`private-data_backup.conf.example`) sert de modèle : profils
(`SOURCES`), binaires surveillés (`COMMANDS`),
exclusions (`EXCLUDES`), stockage, rétention, instantanés, journalisation,
chiffrement. Les blocs `# >>> NOM` / `# <<< NOM` sont réécrits par
`profile-add`/`profile-remove` et par la TUI ; les commentaires doivent rester
en dehors.

## Prérequis

**Obligatoires** — vérifiés au démarrage, tous les manquants sont signalés
d'un coup (code retour 1) : `bash`, `tar`, `find`, `sort`, `awk`, `stat`,
`findmnt`, `flock` (util-linux), `date`, `timeout`, `du`, `df`, `readlink`
(coreutils), `pgrep` (procps-ng).

**Conditionnels** :

| Outil | Requis quand |
|---|---|
| `age` | le chiffrement est activé (`ENCRYPT=age`) |
| `gum` | lancement de l'interface texte |
| `systemctl` / `systemd` | utilisation des sauvegardes automatiques (`timer-*`) |
| `loginctl` | contrôle et activation du linger |
| `pkexec` | `timer-linger`, `timer-shutdown-enable/disable` (élévation) |
| `notify-send` | notifications de report (facultatif : repli sur le journal) |
| `awk` | interface texte (mise en forme des tailles) |
