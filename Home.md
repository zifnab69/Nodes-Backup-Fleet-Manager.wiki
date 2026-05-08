Welcome to the Meshtastic-Configuration-Manager wiki!

Auteur : zifnab69_fr@yahoo.fr
Version : 1.1
Langage : Python 3.8+
Licence : Freeware — © zifnab69_fr@yahoo.fr
Compatibilité matérielle : T-Echo, ESP32 V3 (et tout nœud Meshtastic connecté via USB)
---
Présentation
Meshtastic Config Manager est un outil graphique (GUI) développé en Python/Tkinter permettant de sauvegarder, gérer et restaurer la configuration complète de nœuds Meshtastic via connexion USB. Il est conçu pour les utilisateurs gérant plusieurs appareils (équipe, flotte événementielle, expédition).
L'interface propose deux modes d'utilisation :
Backup individuel : export complet d'un nœud vers un fichier JSON
Profil Flotte : génération d'une config épurée et déployable sur n'importe quel nœud de la flotte
---
Fonctionnalités
Export de configuration
Export complet de la config d'un nœud connecté en USB vers un fichier JSON
Données exportées : owner, LoRa, Bluetooth, réseau, position, puissance, display, modules, canaux, nœuds connus
Nommage libre du fichier de destination
Export multi-nœuds séquentiel sans quitter l'application
Gestion des fichiers de sauvegarde
Affichage tabulaire des fichiers JSON (colonnes : Type, Fichier, Modèle, Canal 0, Canal 1, Date)
Code couleur : vert = backup complet, bleu = profil flotte
Tri automatique par date décroissante
Actions disponibles : Actualiser, Voir contenu, Copier fichier, Supprimer, Choisir un autre fichier
Éditeur de champs clés
Modification des champs courants d'un JSON sans outil externe :
Nom long / nom court du nœud (owner)
Région LoRa (liste déroulante avec labels humains, stockage entier)
Modem preset (liste déroulante descriptive, ex : `LONG_FAST — longue portée, débit modéré`)
Nom des canaux 0 et 1
Génération de Profil Flotte
Génère une config épurée à partir d'un export complet. Le profil flotte :
Conserve : admin_key, config LoRa, canaux (avec PSK), modules, Bluetooth, display, position, power
Supprime : clé publique/privée, identifiant hardware, owner, nœuds connus, credentials WiFi, compteurs
Restauration de configuration
Restauration d'un fichier JSON vers un nœud connecté en USB
Injection des valeurs dans l'objet protobuf avant écriture (écrasement total garanti)
Écriture canal par canal avec `writeChannel()` — la PSK est préservée, seuls le nom et le rôle sont modifiés
Vérification d'intégrité automatique avant toute restauration
Vérification d'intégrité
Avant chaque restauration, le fichier est validé :
Présence de `local_config` et `local_config.lora`
Présence de la section `channels`
Cohérence de la config LoRa (région, modem_preset)
En cas d'anomalie, un avertissement s'affiche et l'utilisateur peut annuler ou forcer la restauration.
---
Interface utilisateur
L'interface est organisée en deux onglets :
Onglet Principal
Section	Contenu
Dossier de travail	Sélection du dossier de stockage des JSON
Port COM	Détection automatique ou saisie manuelle du port USB
Export	Export complet, export multi-nœuds séquentiel
Fichiers de sauvegarde	Treeview tabulaire + boutons d'action
Import / Restaurer	Éditeur de champs, restauration vers l'appareil
Barre de statut	Retour en temps réel sur chaque opération
Onglet Aide
Guide d'utilisation complet et scrollable intégré directement dans l'application, couvrant : prérequis, connexion, export, gestion des fichiers, profil flotte, éditeur, restauration, bonnes pratiques.
---
Prérequis
Logiciels
Python 3.8 ou supérieur
Packages : `meshtastic`, `pyserial`
```bash
pip install meshtastic pyserial
```
Matériel
Câble USB DATA (pas un câble de charge uniquement)
Pilotes USB installés : CP210x (Silicon Labs) ou CH340 selon le modèle
Nœud Meshtastic allumé en mode normal (pas en mode DFU/bootloader)
---
Installation et lancement
Depuis le source Python
```bash
python meshtastic_config_manager_v2.3.py
```
Depuis l'exécutable Windows
Double-clic sur `meshtastic_config_manager_v2.3.exe` — aucune installation Python requise.
Compilation de l'EXE (Windows)
```bat
pyinstaller --onefile --noconsole --icon=app_icon.ico --version-file=version_info.txt --upx-dir=C:\tools\upx meshtastic_config_manager_v2.3.py
```
---
Mappings LoRa
Régions
Code	Valeur	Zone
0	UNSET	Non défini
1	US	États-Unis 902-928 MHz
2	EU_433	Europe 433 MHz
3	EU_868	Europe 868 MHz ← France
4	CN	Chine 470-510 MHz
5	JP	Japon 920-928 MHz
6	ANZ	Australie/NZ 915-928 MHz
9	RU	Russie 868 MHz
13	LORA_24	Mondial 2.4 GHz
Modem Presets
Valeur	Code	Description
0	LONG_FAST	Longue portée, débit modéré — défaut
1	LONG_SLOW	Très longue portée, débit lent
2	VERY_LONG_SLOW	Portée maximale, débit très lent
3	MEDIUM_SLOW	Portée moyenne, débit lent
4	MEDIUM_FAST	Portée moyenne, débit rapide
5	SHORT_SLOW	Courte portée, débit lent
6	SHORT_FAST	Courte portée, débit rapide
7	LONG_MODERATE	Longue portée, débit modéré+
8	SHORT_TURBO	Courte portée, débit maximum
---
Architecture technique
Structure du JSON exporté
```json
{
  "_export_date": "2025-06-15T14:32:00",
  "_app_version": "2.3",
  "owner": {
    "long_name": "Hellfest-Alpha",
    "short_name": "HFA",
    "hw_model": "T_ECHO"
  },
  "local_config": {
    "lora": { "region": 3, "modem_preset": 0, "use_preset": true },
    "bluetooth": { "enabled": true, "mode": 0 },
    "device": { ... },
    "display": { ... }
  },
  "module_config": {
    "telemetry": { ... },
    "canned_message": { ... }
  },
  "channels": {
    "0": { "settings": { "name": "LongFast" }, "role": 1 },
    "1": { "settings": { "name": "Hellfest" }, "role": 2 }
  }
}
```
Mécanisme de restauration
La restauration utilise l'API Python Meshtastic et `google.protobuf.json_format.ParseDict` :
`proto_obj.Clear()` — réinitialise la section protobuf cible (écrasement total, pas de merge)
`ParseDict(section_data, proto_obj)` — injecte les valeurs JSON dans l'objet protobuf
`writeConfig(section_name)` — envoie la section au nœud via USB
Pour les canaux : `getChannelByChannelIndex(i)` → modification du nom/rôle → `writeChannel(i)` (PSK préservée)
Sections gérées à la restauration
Section	Type	Méthode	Écrasement total
owner	local_config	`setOwner()`	✅
lora, device, display, power, network, position, bluetooth	local_config	`Clear()` + `ParseDict()` + `writeConfig()`	✅
mqtt, telemetry, canned_message, store_forward, …	module_config	`Clear()` + `ParseDict()` + `writeConfig()`	✅
channels (nom, rôle)	channels	`getChannelByChannelIndex()` + `writeChannel()`	✅
PSK des canaux	channels	— non modifiée	✅ préservée
---
Conseils et bonnes pratiques
Toujours exporter avant de restaurer une configuration différente
Nommer les fichiers de façon explicite : `meshtastic_backup_HELLFEST_2025_alpha.json`
Les profils flotte peuvent être partagés entre membres d'une équipe — ils ne contiennent pas d'identifiants sensibles
En cas d'échec d'export avec Timeout : débrancher/rebrancher le câble et réessayer
Sous Windows : vérifier le Gestionnaire de périphériques > Ports (COM et LPT) pour identifier le bon port
Après une restauration, redémarrer le nœud pour appliquer tous les paramètres
Le fichier JSON est lisible et éditable manuellement avec tout éditeur de texte
---
Dépannage
Problème	Cause probable	Solution
Aucun port COM détecté	Câble de charge, pilote absent	Vérifier câble DATA + installer CP210x ou CH340
Export Timeout	Nœud en mode DFU ou déconnecté	Rebrancher, vérifier que le nœud est allumé normalement
Restauration sans effet	Nœud non redémarré	Redémarrer manuellement après restauration
Nom de canal non modifié	Structure JSON inattendue	Vérifier que les canaux sont au format `{"0": {...}, "1": {...}}`
Fenêtre trop petite	Résolution écran	Redimensionner manuellement ou modifier `geometry("840x900")` dans le script
---
Changelog
v2.3
Ajout onglet Aide intégré avec guide complet scrollable
Remplacement de la Listbox par un Treeview tabulaire (6 colonnes alignées)
Listes déroulantes lisibles pour région LoRa et modem preset (stockage en entier, pas de casse JSON)
Affichage et édition du canal 1 (secondaire)
Restauration fiable via `proto_obj.Clear()` + `ParseDict()` (écrasement total garanti)
Correction de l'écriture des canaux : format dict `{"0":...}` correctement parsé
Icône embarquée en base64, copyright intégré
Boutons Export et Restaurer en bleu pâle pour meilleure visibilité
Bouton "Choisir un autre fichier" déplacé dans le panneau fichiers
---
© zifnab69_fr@yahoo.fr — Meshtastic Config Manager v2.3