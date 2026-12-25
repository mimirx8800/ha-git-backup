# Mon premier Home Assistant avec GitHub et ChatGPT

**Objectif de la première séance** — Créer un interrupteur virtuel qui affiche une notification, sauvegarder cette règle dans votre dépôt privé et demander à ChatGPT de l’expliquer. Vous pourrez tout tester sans acheter de capteur, installer de logiciel Git sur votre ordinateur ou commander un appareil réel.

Ce parcours utilise **Home Assistant OS** et **Git Config Backup Fixed 1.1.3**. Les intitulés varient légèrement selon la langue et la version. Les noms anglais entre parenthèses vous aideront sur GitHub.

> [!TIP]
> Ouvrez ce guide sur un ordinateur. Gardez trois autres onglets pour Home Assistant, GitHub et ChatGPT. Sur téléphone, ouvrez le menu ☰ pour retrouver la barre latérale. Vous pouvez vous arrêter à chaque ligne **Point de contrôle** et reprendre plus tard.

## Où commencer ?

| Votre situation | Prochaine étape |
| --- | --- |
| Le boîtier sort de sa boîte | [1. Premier démarrage](#1-premier-demarrage) |
| Vous voyez le tableau de bord | [2. Repères et sauvegarde](#2-reperes-et-sauvegarde) |
| Vous voulez essayer une règle sans matériel | [3. Premier exercice](#3-premier-exercice) |
| Votre première automatisation fonctionne | [4. Créer le dépôt privé](#4-creer-le-depot-prive) |
| Votre dépôt privé contient déjà un README | [5. Installer le module et la clé](#5-installer-le-module-et-la-cle) |
| La clé publique est enregistrée sur GitHub | [6. Première sauvegarde Git](#6-premiere-sauvegarde-git) |
| Vous voyez vos fichiers sur GitHub | [7. Poser une question à ChatGPT](#7-poser-une-question-a-chatgpt) |
| Vous voulez aller plus loin | [8. Essayer Codex](#8-essayer-codex) · [9. Revenir en arrière](#9-revenir-en-arriere) |
| Quelque chose bloque | [10. Dépannage](#10-depannage) · [11. Aide-mémoire](#11-aide-memoire) |

<a id="1-premier-demarrage"></a>
## 1. Premier démarrage

### Choisir le bon chemin

| Matériel ou écran | Que faire ? |
| --- | --- |
| Home Assistant Green | Reliez le boîtier à la box par Ethernet, puis branchez l’alimentation. Le système est préinstallé. |
| Raspberry Pi neuf | Suivez le [guide illustré Raspberry Pi](https://www.home-assistant.io/installation/raspberrypi/) pour installer **Home Assistant OS** adapté à votre modèle. Préparez un support dédié, vérifiez sa capacité et son nom avant l’écriture, qui efface son contenu. Branchez le réseau puis l’alimentation. |
| Mini-PC ou machine virtuelle | Choisissez le [guide adapté au matériel](https://www.home-assistant.io/installation/). Sur un PC déjà utilisé, ne remplacez pas son système par une image disque. Une machine virtuelle Home Assistant OS permet de conserver le système existant. |
| Vous voyez déjà votre maison dans Home Assistant | Passez à la section 2. Inutile de réinstaller. |
| Vous utilisez Home Assistant Container sous Docker | Vous pouvez faire l’exercice de la section 3. Ce module utilise le gestionnaire d’applications de Home Assistant OS. N’effacez rien pour tenter de faire apparaître la boutique. |

### Ouvrir la maison dans le navigateur

1. Connectez l’ordinateur au réseau de la maison. Évitez le Wi-Fi invité. Sur téléphone, utilisez le Wi-Fi de la maison.
2. Dans la **barre d’adresse**, ouvrez [homeassistant.local](http://homeassistant.local/), puis [homeassistant.local:8123](http://homeassistant.local:8123/) si nécessaire. Au premier démarrage, la préparation peut prendre 20 minutes ou davantage. Laissez le boîtier connecté à Internet.
3. Si le nom ne répond pas, ouvrez la liste des appareils connectés de votre box. Repérez Home Assistant et son adresse IP. Si elle vaut par exemple `192.168.1.42`, tapez `http://192.168.1.42:8123`. Remplacez les chiffres par les vôtres. Aucune ouverture de port sur la box n’est nécessaire.
4. Sur l’écran d’accueil, choisissez la création d’une nouvelle maison. Si vous avez déjà une installation à restaurer, choisissez la restauration et utilisez sa sauvegarde.
5. Pour une maison neuve, créez le **compte propriétaire local**. Conservez l’identifiant et le mot de passe dans votre gestionnaire de mots de passe. Ce compte est distinct de GitHub et de ChatGPT.
6. Vérifiez le lieu, les unités et le fuseau horaire. En Belgique, choisissez `Europe/Brussels`. Examinez les choix de partage de données. Les appareils découverts peuvent attendre.
7. Ajoutez la page à vos favoris. Si vous voulez utiliser votre téléphone, ouvrez l’application officielle **Home Assistant** sur le même Wi-Fi, sélectionnez votre serveur et connectez-vous avec le compte local.

**Point de contrôle** — Vous retrouvez le tableau de bord et le menu **Paramètres** après avoir fermé puis rouvert l’onglet.

<a id="2-reperes-et-sauvegarde"></a>
## 2. Repères et sauvegarde

### Les mots que vous verrez à l’écran

| Mot | Exemple concret |
| --- | --- |
| Intégration | Le lien entre Home Assistant et une marque ou un service. |
| Appareil | Une prise connectée du bureau. |
| Entité | Une fonction ou une mesure, par exemple `switch.prise_bureau` ou `sensor.puissance_bureau`. Un appareil peut en fournir plusieurs. |
| État | La valeur actuelle d’une entité, comme `on`, `off` ou `18.5`. |
| Entrée ou assistant (*helper*) | Un élément virtuel que vous créez, par exemple un interrupteur pour vos essais. |
| Automatisation | Une règle qui démarre sur un événement, vérifie éventuellement des conditions puis effectue des actions. |
| Script | Une suite d’actions que vous pouvez lancer vous-même ou depuis une règle. |
| Tableau de bord | La page où vous rassemblez des commandes et des mesures sous forme de cartes. |
| Application ou module complémentaire | Un programme installé à côté de Home Assistant, comme Git Config Backup Fixed. |

Pour ajouter plus tard un appareil réel, ouvrez **Paramètres → Appareils et services → Intégrations**. Sélectionnez **Configurer** sur un appareil reconnu ou **Ajouter une intégration** et cherchez sa marque. Suivez les instructions du fabricant, attribuez une pièce, puis ouvrez la fiche de l’appareil pour repérer ses entités. Commencez par une mesure que vous pouvez vérifier, comme une température.

### Préparer une sauvegarde de secours

1. Ouvrez **Paramètres → Système → Sauvegardes**. Si un assistant apparaît, configurez les sauvegardes automatiques. Une sauvegarde quotidienne est un bon point de départ si vous disposez d’assez d’espace.
2. Téléchargez le **kit d’urgence** et conservez-le en lieu sûr, hors du boîtier. Il contient la clé nécessaire pour les sauvegardes chiffrées. Gardez les anciens kits si vous changez de clé.
3. Cliquez sur **Sauvegarder maintenant**. Choisissez une sauvegarde manuelle complète en incluant les données disponibles. Donnez-lui un nom reconnaissable, par exemple `Avant mes essais`.
4. Attendez la fin. Ouvrez la sauvegarde, puis son menu de téléchargement. Conservez une copie en dehors de Home Assistant. Protégez le fichier téléchargé, qui peut contenir des identifiants. Ne le déposez jamais sur GitHub ou dans une conversation.

**Point de contrôle** — Vous savez retrouver la sauvegarde et le kit même si le boîtier ne démarre plus. [Guide officiel des sauvegardes](https://www.home-assistant.io/common-tasks/general/backups/).

<a id="3-premier-exercice"></a>
## 3. Premier exercice

Vous allez fabriquer un bouton de test à deux positions. Quand il passe de désactivé à activé, une notification apparaît dans Home Assistant. Vous pourrez ensuite demander à ChatGPT de retrouver cette règle dans une sauvegarde.

### A. Créer l’interrupteur virtuel

1. Allez dans **Paramètres → Appareils et services → Entrées** (*Helpers*, parfois « Assistants »). Sur petit écran, faites défiler les onglets.
2. Cliquez sur **Créer une entrée** et choisissez **Interrupteur** (*Toggle*, domaine `input_boolean`). Évitez le bouton poussoir, qui ne garde pas de position.
3. Nommez-le **Test GitHub**, puis validez. Ouvrez sa fiche. Dans les paramètres ⚙ de l’entité, relevez son **identifiant**. Il ressemblera à `input_boolean.test_github`. Utilisez celui affiché chez vous même s’il se termine par `_2`.
4. Dans la fiche de l’entité, passez sur marche puis sur arrêt. Laissez-le sur **arrêt**. Si vous avez fermé la fiche, recherchez **Test GitHub** sous **Appareils et services → Entités**.

### B. Créer la règle avec les menus

1. Allez dans **Paramètres → Automatisations et scènes → Automatisations → Créer une automatisation**. Choisissez une nouvelle automatisation vide.
2. Dans **Quand**, sélectionnez **Ajouter un déclencheur → Entité → État**. Recherchez **Test GitHub**. Choisissez **De** désactivé (`off`) **À** activé (`on`). Laissez l’attribut et la durée vides.
3. Laissez **Et si** vide. Pour cet essai, aucune condition supplémentaire n’est nécessaire.
4. Dans **Alors faire**, ajoutez une action. Cherchez **notification persistante** ou `persistent_notification.create`. Choisissez **Créer une notification persistante**. Elle s’affichera dans Home Assistant, même si vous n’avez pas installé l’application mobile.
5. Saisissez **Mon premier test** comme titre et **L’interrupteur virtuel vient de passer sur marche.** comme message. Laissez l’identifiant de notification vide.
6. Enregistrez sous **Essai GitHub – notification**. Vérifiez que l’automatisation est activée.

### C. Vérifier ce qui s’est réellement passé

Retournez à l’entité **Test GitHub** et basculez-la sur marche. Ouvrez les notifications de Home Assistant 🔔. Effacez le message, repassez sur arrêt, puis sur marche. Un nouveau message doit apparaître uniquement lors du passage sur marche.

Dans l’automatisation, ouvrez **Traces** depuis la barre supérieure ou le menu ⋮. Sélectionnez le dernier essai et suivez le chemin du déclencheur jusqu’à l’action. Le bouton **Exécuter les actions** permet de vérifier le message seul. Pour vérifier le déclencheur, il faut vraiment basculer l’interrupteur.

<details>
<summary>À quoi ressemble cette règle dans un fichier YAML ?</summary>

YAML est le format texte de nombreuses règles Home Assistant. Les espaces au début des lignes indiquent ce qui va ensemble. Voici un exemple de lecture. Si vous avez suivi les menus, **ne le collez pas une deuxième fois**.

```yaml
alias: "Essai GitHub – notification"
triggers:
  - trigger: state
    entity_id: input_boolean.test_github
    from: "off"
    to: "on"
conditions: []
actions:
  - action: persistent_notification.create
    data:
      title: "Mon premier test"
      message: "L’interrupteur virtuel vient de passer sur marche."
mode: single
```

Dans l’éditeur de cette automatisation, **⋮ → Modifier en YAML** permet de comparer. Revenez en mode visuel sans changer le contenu. Le fichier complet `automations.yaml` contient une liste de règles avec des identifiants. Ne le remplacez jamais par cet exemple isolé.

</details>

**Point de contrôle** — Vous avez vu le message deux fois. Laissez l’interrupteur sur arrêt. Faites une nouvelle sauvegarde complète si vous souhaitez conserver cet exercice avant la suite.

<a id="4-creer-le-depot-prive"></a>
## 4. Créer le dépôt privé

Un **dépôt** est un dossier avec un historique. Chaque enregistrement dans cet historique s’appelle un **commit**. Une **branche** est une version de travail de ce dossier. Pour l’instant, vous n’en utiliserez qu’une, appelée `main`.

| Emplacement | À quoi sert-il ? | Qui y écrit ? |
| --- | --- | --- |
| [mimirx8800/ha-git-backup](https://github.com/mimirx8800/ha-git-backup) | Distribuer l’application publique et ce guide | Les responsables de l’application |
| `VOTRE_PSEUDO/home-assistant-chatgpt` | Garder les copies privées de votre maison | Votre application via sa propre clé |
| Votre Home Assistant | Faire fonctionner la maison | Vous, avec les menus habituels |

### Créer le compte et le dossier

1. Sur [github.com](https://github.com/), cliquez sur **Sign up** pour créer un compte ou **Sign in** pour vous connecter. Validez votre adresse e-mail. Activez l’authentification à deux facteurs et gardez les codes de récupération hors du dépôt.
2. Cliquez sur votre photo puis **Your profile**. Notez le pseudo qui apparaît après `github.com/`. Il peut différer de votre nom affiché.
3. Ouvrez [New repository](https://github.com/new). Sous **Owner**, choisissez votre compte personnel. Dans **Repository name**, entrez `home-assistant-chatgpt`.
4. Sélectionnez **Private** 🔒. Activez **Add README**. Laissez les choix de licence et de `.gitignore` sur leur valeur vide. Cliquez sur **Create repository**.
5. Ouvrez l’onglet **Code**. Contrôlez les trois repères ci-dessous avant de continuer.

| Sur l’écran GitHub | Ce que vous devez voir |
| --- | --- |
| À côté du nom | **Private** |
| Sélecteur de branche, au-dessus des fichiers | **main** |
| Liste des fichiers | **README.md** avec un premier commit |

> [!IMPORTANT]
> Dans la version 1.1.3, l’application essaie de récupérer la branche distante avant son premier envoi. Un dépôt complètement vide n’a encore aucune branche. Si vous voyez **Quick setup** et n’avez pas encore configuré le module, cliquez sur **creating a new file**, nommez le fichier `README.md`, saisissez `# Ma maison`, puis **Commit changes**. Vérifiez le nom de la branche. Si vous avez déjà tenté un envoi, voyez la section 10.

Si la branche porte un autre nom, le plus simple sur ce nouveau dépôt consiste à choisir ce nom exact à l’étape 6 dans `branch` et à le substituer à `main` dans le reste du guide.

Cliquez sur le bouton vert **Code → Local → SSH**, puis sur l’icône de copie. Gardez cette adresse dans un bloc-notes. Elle doit ressembler à `git@github.com:VOTRE_PSEUDO/home-assistant-chatgpt.git`. Le début `git@` est normal. Vous n’avez aucune commande à exécuter. Ne mettez aucun autre projet ou document personnel dans ce dépôt.

<a id="5-installer-le-module-et-la-cle"></a>
## 5. Installer le module et la clé

### A. Ajouter la source publique dans Home Assistant

[Ouvrir la fenêtre d’ajout du dépôt dans Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmimirx8800%2Fha-git-backup)

Si ce lien vous demande l’adresse de votre instance, utilisez celle qui ouvre votre maison à l’étape 1. Vous pouvez aussi tout faire à la main.

1. Ouvrez **Paramètres → Applications → Installer une application**. Sur les anciennes versions, cherchez **Modules complémentaires → Boutique**.
2. Dans **⋮ → Dépôts**, collez uniquement cette adresse publique.

   ```text
   https://github.com/mimirx8800/ha-git-backup
   ```

3. Cliquez sur **Ajouter**, attendez la fin puis fermez la fenêtre. Si le dépôt apparaît déjà, fermez simplement la fenêtre.
4. Recherchez **Git Config Backup Fixed**. Vérifiez le mot **Fixed** et la source `mimirx8800`. Lisez les permissions. Cette application peut écrire dans votre configuration, même si sa fonction de déploiement est initialement désactivée. Installez-la uniquement si vous faites confiance à sa source.
5. Cliquez sur **Installer** et attendez la fin. Le premier démarrage se prépare ci-dessous. HACS, un terminal SSH et un compte GitHub du développeur sont inutiles ici.

### B. Générer la clé sur votre boîtier

Dans la fiche de l’application, ouvrez **Configuration**. Affichez les options facultatives si nécessaire. Pour cette première étape, utilisez les champs du formulaire.

| Champ | Valeur pour générer la clé |
| --- | --- |
| `auto_generate_ssh_key` | Activé |
| `repository_url` | Vide pour l’instant |
| `username`, `password`, `ssh_key` | Vides |
| `deploy_enabled`, `watch_realtime` | Désactivés |

Cliquez sur **Enregistrer**. Retournez dans **Informations** et cliquez sur **Démarrer** ou **Redémarrer** si elle est déjà lancée. Ici, on redémarre seulement l’application Git. Cliquez sur **Ouvrir l’interface Web**.

Sous **SSH Public Key**, sélectionnez toute la ligne qui commence par `ssh-ed25519`, jusqu’au dernier caractère. Même si elle s’affiche sur plusieurs lignes, copiez-la en une seule fois. L’état d’attente d’un dépôt est prévu à cette étape.

> La clé **publique** sert à reconnaître votre boîtier sur GitHub. La clé **privée** reste dans l’application. Si un texte commence par `-----BEGIN OPENSSH PRIVATE KEY-----`, ne le copiez nulle part. Aucun mot de passe GitHub ni jeton Home Assistant n’est à envoyer à ChatGPT.

### C. Donner à cette clé l’accès au seul dépôt privé

1. Revenez dans votre dépôt **home-assistant-chatgpt** sur GitHub. Cliquez sur **Settings** dans la barre du dépôt, parfois sous **…**. Les réglages du profil ne servent pas ici.
2. Ouvrez **Deploy keys → Add deploy key**. Sous **Title**, écrivez `Home Assistant maison`. Collez la ligne publique dans **Key**.
3. Cochez **Allow write access** pour autoriser l’envoi des sauvegardes. Cliquez sur **Add key**. Confirmez votre identité si GitHub le demande.
4. Vérifiez que la clé figure dans **Deploy keys** avec accès en écriture. Si vous gérez deux maisons, créez un dépôt et une paire de clés par installation.

**Point de contrôle** — Votre dépôt est privé, il possède une branche et sa clé appartient à votre propre Home Assistant. À ce stade, ChatGPT n’a reçu aucune autorisation via cette clé.

<a id="6-premiere-sauvegarde-git"></a>
## 6. Première sauvegarde Git

### A. Contrôler les données qui vont quitter la maison

Prenez cette décision **avant** de renseigner l’adresse privée. Une fois la sauvegarde envoyée, retirer un fichier de la dernière version laisse ses anciennes copies dans l’historique.

- Le module copie notamment des fichiers YAML, des scripts et des modèles. Les fichiers `secrets.yaml`, `.storage/`, `zigbee2mqtt/`, `www/`, `custom_components/`, les bases de données et les journaux habituels sont exclus par les règles du module.
- Un mot de passe ou une URL avec jeton dans un autre fichier peut partir avec celui-ci. Si vous avez déjà configuré des services, vérifiez vos fichiers et vos automatisations. Utilisez [les secrets Home Assistant](https://www.home-assistant.io/docs/configuration/secrets/) lorsque le champ les accepte ou ajoutez le fichier sensible à `exclude_patterns` sans effacer les exclusions existantes.
- Le module **génère** aussi des rapports dans `debug/`. Malgré le filtrage, les noms de pièces, l’activité ou l’historique d’entités peuvent révéler des habitudes. Si vous ne souhaitez pas transmettre ces informations à GitHub, arrêtez-vous avant l’envoi. Vous pouvez toujours poser des questions sur un extrait anonymisé.
- Pour lire les fichiers d’une installation existante, vous pouvez installer l’application **File editor** dans la boutique Home Assistant. Ouvrez le dossier de configuration et consultez les fichiers sans les enregistrer. Si vous ne savez pas évaluer une donnée sensible, reportez l’envoi.

### B. Compléter le formulaire

Revenez dans **Git Config Backup Fixed → Configuration**. Conservez les listes de filtres et les autres options. Dans le formulaire, utilisez les valeurs de droite sans ajouter de guillemets.

| Option | Valeur de départ |
| --- | --- |
| `repository_url` | Collez l’adresse **SSH de votre dépôt privé** copiée à l’étape 4. |
| `branch` | `main` ou le nom exact vérifié à l’étape 4 |
| `auto_generate_ssh_key` | Activé, pour réutiliser la clé déjà générée |
| `backup_interval_hours` | `24` |
| `backup_on_start` | Désactivé. La version 1.1.3 ignore les sauvegardes au démarrage. |
| `watch_realtime` | Désactivé pendant l’apprentissage |
| `deploy_enabled` | Désactivé |
| `username`, `password`, `ssh_key`, `cron_schedule` | Vides |

Enregistrez puis redémarrez **l’application Git**. Dans **Informations**, activez le démarrage automatique de l’application au démarrage du boîtier si vous voulez que la planification reprenne après un redémarrage. Cette option lance l’application. Elle ne déclenche pas une copie immédiate.

### C. Suivre le trajet de votre règle

1. Cliquez sur **Ouvrir l’interface Web → Run Backup Now** une seule fois. Suivez **Backup status**. Si une erreur apparaît, consultez l’onglet **Journal** de l’application et la section 10.
2. Dans le dépôt privé, cliquez sur **Code**, sélectionnez la branche de sauvegarde et actualisez la page. Vérifiez la présence de `configuration.yaml`, `automations.yaml` et, si les diagnostics ont réussi, du dossier `debug/`.
3. Ouvrez `automations.yaml`. Utilisez la recherche du navigateur avec **Ctrl + F** ou **⌘ + F** et recherchez `Essai GitHub`. Vérifiez le titre et le message de la section 3.
4. Vérifiez que `secrets.yaml` est absent. Inspectez les données visibles dans `debug/` avant de connecter ChatGPT. Un dépôt privé reste une copie hébergée en ligne.

**Point de contrôle** — Vous avez retrouvé votre message sur GitHub. Si seul le README apparaît, résolvez d’abord l’envoi. Une connexion à ChatGPT ne fera pas apparaître des fichiers qui ne sont pas arrivés sur GitHub.

<a id="7-poser-une-question-a-chatgpt"></a>
## 7. Poser une question à ChatGPT

### Autoriser la lecture

1. Ouvrez [ChatGPT](https://chatgpt.com/) avec votre propre compte. Dans votre profil, ouvrez **Paramètres**, puis **Applications** ou **Plugins**. Recherchez **GitHub** et choisissez **Connecter**. La disponibilité dépend de votre offre, de l’espace de travail et du mode de conversation.
2. Sur GitHub, vérifiez quel compte est affiché. Si le choix est proposé, sélectionnez **Only select repositories** et cochez uniquement **home-assistant-chatgpt**. Examinez les permissions, puis autorisez la connexion. Vous pouvez ajuster cette sélection dans [les installations GitHub](https://github.com/settings/installations) avec **Configure**.
3. Revenez dans ChatGPT. Ouvrez une nouvelle conversation et sélectionnez GitHub dans les outils si nécessaire. Collez le texte ci-dessous en remplaçant `VOTRE_PSEUDO`.

> Je débute sur Home Assistant. Utilise GitHub pour ouvrir VOTRE_PSEUDO/home-assistant-chatgpt, branche main. Lis automations.yaml. Retrouve la règle « Essai GitHub – notification ». Donne-moi son identifiant d’entité, son déclencheur et le texte exact de la notification. Explique-moi comment la tester depuis les menus. Si tu ne peux pas lire le fichier, dis-le clairement. Ne modifie rien.

**Vérification** — Comparez la réponse au fichier ouvert dans GitHub. Pour une preuve supplémentaire, changez vous-même le message dans l’éditeur Home Assistant, enregistrez, cliquez sur **Run Backup Now**, vérifiez GitHub, puis demandez à ChatGPT de relire le texte sans lui donner le nouveau message.

### Quels fichiers demander ?

| Question | Fichiers à examiner s’ils sont disponibles |
| --- | --- |
| Où mes règles sont-elles chargées ? | `configuration.yaml`, puis les fichiers indiqués par `!include` |
| Pourquoi cette règle se déclenche-t-elle ? | `automations.yaml`, `scripts.yaml` et la trace consultée dans Home Assistant |
| Quel était l’état d’un capteur ? | `debug/states.yaml` et la date de collecte |
| Qu’est-ce qui a changé récemment ? | `debug/changes.yaml` et `debug/history_24h.yaml` |
| Une entité manque-t-elle ? | `debug/inventory.yaml`, `debug/health.yaml` et la liste des entités dans Home Assistant |
| Le dernier contrôle signalait-il une erreur ? | `debug/config_check.yaml` |

La copie est **datée et filtrée**. Un interrupteur virtuel créé dans les menus peut être absent des fichiers de configuration copiés, car Home Assistant le conserve dans `.storage`. La règle qui utilise cet interrupteur peut, elle, être visible. Une entité absente d’un rapport ne prouve pas qu’elle a été supprimée.

### Deux demandes à garder sous la main

> Je veux comprendre une panne survenue le [date] à [heure locale] dans la règle [nom]. Consulte la dernière sauvegarde de mon dépôt privé. Indique d’abord si les données couvrent cette période. Sépare les faits, les hypothèses et le prochain contrôle à effectuer dans Home Assistant. Si une trace manque, explique-moi où la trouver. Lecture seule.

> Je souhaite [objectif]. Regarde quelles entités de ma maison pourraient convenir. N’invente aucun identifiant. Propose d’abord une solution par les menus, explique les effets possibles et donne-moi un test réversible. Attends avant de modifier des fichiers.

**Vous pouvez vous arrêter ici.** Vous avez relié Home Assistant à ChatGPT via GitHub. Laissez `deploy_enabled` désactivé si vous souhaitez simplement comprendre votre configuration. La lecture du dépôt ne permet pas de piloter les appareils en direct.

<a id="8-essayer-codex"></a>
## 8. Essayer Codex, en option

Pour ce premier essai, vous allez changer uniquement la phrase de la notification. Choisissez un moment où aucune automatisation importante n’est en cours. Un rechargement peut interrompre des règles qui attendent la fin d’un délai.

### Comprendre les deux branches

- **main** garde l’état sauvegardé de la maison. Les modifications faites directement ici risquent d’être remplacées à la prochaine sauvegarde.
- **chatgpt-changes** contient une proposition. Elle n’est appliquée qu’après votre intervention dans le module. **Ne cliquez pas sur Merge** pour cette procédure.

### A. Préparer une seule modification

1. Créez une sauvegarde complète Home Assistant selon la section 2. Lancez aussi **Run Backup Now**. Sur GitHub, vérifiez l’heure de la copie et notez le texte actuel de votre message.
2. Ouvrez [Codex](https://chatgpt.com/codex) si votre compte y a accès. Connectez GitHub si demandé. Dans le sélecteur de dépôt ou la configuration de l’environnement, choisissez uniquement votre dépôt privé et la branche de départ `main`. Vérifiez les permissions avant d’autoriser l’écriture. [Aide Codex](https://developers.openai.com/codex/cloud/).
3. Dans une nouvelle tâche, envoyez la demande suivante. Évitez de modifier vos automatisations dans Home Assistant pendant cet essai.

> Utilise le dépôt privé VOTRE_PSEUDO/home-assistant-chatgpt. Pars de la dernière version de main et crée une branche chatgpt-changes. Si elle existe déjà, arrête-toi. Dans automations.yaml, retrouve la seule automatisation « Essai GitHub – notification ». Modifie uniquement le texte de son message en « Le test avec Codex a réussi. ». Conserve l’identifiant, le déclencheur, le titre, le reste du fichier et sa mise en forme. Si la règle est absente ou ambiguë, ne change rien. Publie la branche sur GitHub sans la fusionner. Montre la différence et donne-moi le nom exact de la branche distante. Ne touche à aucun autre fichier.

Selon l’interface, Codex peut proposer **Créer une pull request** pour publier son travail. Une pull request sert à examiner une proposition. Vous pouvez l’ouvrir dans le dépôt privé et la laisser sans fusion. Si aucune branche n’est publiée, arrêtez-vous à cette étape. Un résultat visible uniquement dans la conversation ne peut pas être récupéré par le module.

### B. Lire la différence sur GitHub

Ouvrez **Code** et déroulez la liste des branches. Repérez la branche réellement publiée. Si elle porte un nom comme `codex/test-notification`, copiez ce nom complet pour `deploy_branch`. Vérifiez qu’elle se trouve dans votre dépôt.

Dans la demande de modification, ouvrez **Files changed**. En l’absence de demande, utilisez **Pull requests → New pull request** puis choisissez **base** = `main` et **compare** = la branche proposée. L’écran de comparaison suffit.

- La ligne rouge précédée de **−** montre l’ancien message.
- La ligne verte précédée de **+** montre le nouveau message.
- Un seul fichier doit changer, `automations.yaml`. Si une règle est supprimée, si d’autres actions apparaissent ou si tout le fichier est réécrit, ne validez pas.

### C. Appliquer depuis Home Assistant

Dans **Git Config Backup Fixed → Configuration**, conservez tous les autres réglages.

| Champ | Valeur |
| --- | --- |
| `deploy_enabled` | Activé |
| `deploy_branch` | Nom exact de la branche proposée, par exemple `chatgpt-changes`. Jamais `main`. |
| `deploy_require_config_check` | Activé |
| `deploy_auto_reload` | Activé |

1. Enregistrez, redémarrez l’application Git et ouvrez son interface Web.
2. Dans **ChatGPT Config Deploy**, cliquez sur **Preview changes**. Attendez la mise à jour. Sous **Pending**, seul `automations.yaml` doit apparaître. Cet écran liste les fichiers. C’est sur GitHub que vous relisez les lignes.
3. Si la proposition a changé depuis votre lecture, recommencez la comparaison. Si tout correspond, cliquez sur **Apply ChatGPT changes** puis confirmez une seule fois.
4. Le module tente une sauvegarde préalable, contrôle les conflits, installe les fichiers candidats et demande un contrôle à Home Assistant. Si ce contrôle échoue, il tente de restaurer les fichiers précédents. Attendez le résultat avant de toucher à la configuration.
5. En cas de succès, retournez dans Home Assistant. Basculez **Test GitHub** sur arrêt puis marche. Vérifiez le nouveau message dans les notifications et sa présence sur `main` après la sauvegarde finale.
6. Remettez `deploy_enabled` sur désactivé, enregistrez et redémarrez le module. Pour une prochaine proposition, partez du dernier `main` avec une **nouvelle branche** et adaptez `deploy_branch`. Gardez les anciennes propositions si vous en avez encore besoin.

**Limites de la version 1.1.3** — Seuls `automations.yaml`, `scripts.yaml`, `scenes.yaml` et `configuration.yaml` à la racine peuvent être appliqués. Les suppressions et autres chemins sont refusés. Si `configuration.yaml` est concerné, le contrôle est obligatoire et le redémarrage de Home Assistant est manuel. Le premier exercice n’en a pas besoin. Une configuration acceptée peut tout de même produire un comportement indésirable.

<a id="9-revenir-en-arriere"></a>
## 9. Revenir en arrière

| Situation | Marche à suivre |
| --- | --- |
| Vous n’avez pas encore cliqué sur **Apply** | Quittez l’aperçu et désactivez le déploiement. Vous pouvez garder la branche pour la relire. |
| Vous souhaitez annuler le changement de phrase | Dans Home Assistant, ouvrez la règle, rétablissez le message noté à l’étape 8, enregistrez et retestez. Lancez **Run Backup Now**. |
| Une automatisation agit au mauvais moment | Désactivez-la dans **Paramètres → Automatisations et scènes**, vérifiez l’état réel des appareils et consultez les traces. Une action déjà exécutée peut avoir laissé un appareil allumé. |
| Le module affiche un avertissement après application | Vérifiez la règle locale avant de recommencer. Une écriture peut avoir réussi alors que le rechargement ou l’envoi final a échoué. |
| Vous souhaitez supprimer l’exercice | Supprimez d’abord la règle **Essai GitHub – notification**, puis l’entrée **Test GitHub**. Lancez une nouvelle sauvegarde. L’historique Git garde les anciennes versions. |
| Vous avez besoin d’une restauration complète | Dans **Paramètres → Système → Sauvegardes**, choisissez la copie d’avant l’incident et examinez les éléments à restaurer. Une restauration peut écraser des changements plus récents. Si le système est réinstallé, l’écran d’accueil propose la restauration à partir du fichier et de sa clé si nécessaire. |

Pour arrêter le partage, déconnectez GitHub de ChatGPT et retirez l’accès de Codex au dépôt dans les paramètres GitHub. Pour arrêter aussi les sauvegardes Git, arrêtez l’application, désactivez son démarrage automatique et retirez sa clé sous **Settings → Deploy keys**. Ces opérations n’effacent pas les fichiers déjà envoyés.

<a id="10-depannage"></a>
## 10. Dépannage

Cherchez le premier endroit où le résultat attendu manque. Si GitHub ne contient pas la règle, commencez par le journal de l’application Git. Si la règle est visible sur GitHub mais que ChatGPT ne peut pas la lire, vérifiez l’autorisation du compte.

| Ce que vous voyez | Premier contrôle |
| --- | --- |
| La page de la maison ne s’ouvre pas | Vérifiez l’alimentation, le réseau local, puis essayez l’adresse IP avec `:8123`. Au premier démarrage, laissez la préparation se terminer. |
| Le menu Applications manque | Vérifiez que vous êtes propriétaire ou administrateur. Dans **Paramètres → Système → Réparations → ⋮ → Informations système**, recherchez le type d’installation. Container ne propose pas cette boutique. |
| La notification manque | Vérifiez que l’automatisation est activée, que l’entité est la bonne et que vous êtes passé de `off` à `on`. Regardez les notifications dans Home Assistant et la dernière trace. |
| Vous trouvez uniquement Git Config Backup sans « Fixed » | Comparez l’adresse publique à celle de la section 5 et actualisez la boutique. |
| **No SSH key generated** | Videz l’adresse lors du premier démarrage, activez la génération, enregistrez puis redémarrez l’application. Une adresse HTTPS désactive la préparation SSH. |
| **Permission denied (publickey)** | Vérifiez que la clé affichée par le module correspond à celle du dépôt privé et que l’adresse commence par `git@github.com:`. |
| **Repository not found** ou écriture refusée | Copiez de nouveau **Code → SSH** depuis le bon dépôt. Vérifiez le propriétaire, le nom, les droits **Allow write access** et les éventuelles protections de branche. |
| **Could not fetch the remote backup branch** | Ouvrez GitHub et vérifiez que la branche existe et porte exactement le nom indiqué dans `branch`. Vérifiez ensuite la clé, la connexion et le journal. |
| **Remote and local backup histories are unrelated** | Arrêtez les essais. Lisez la procédure ci-dessous. Ne forcez pas l’envoi. |
| ChatGPT ne voit pas le dépôt | Vérifiez le compte connecté et la sélection des dépôts dans GitHub. Essayez une nouvelle conversation avec GitHub activé et donnez le chemin propriétaire/dépôt. |
| La réponse semble ancienne | Lancez **Run Backup Now**, vérifiez le dernier commit et l’heure du rapport concerné, puis demandez une nouvelle lecture avec le nom du fichier. |
| **Deploy branch does not exist** | Vérifiez dans **Code → Branches** que la branche est publiée sur ce dépôt, puis comparez son nom à `deploy_branch`. |
| **Blocked** ou **Conflicts** | Ne forcez rien. Refaites une sauvegarde et demandez une proposition limitée au fichier autorisé depuis le dernier `main`, sur une nouvelle branche. |
| **restart_required** | Une modification de `configuration.yaml` a été acceptée. Vérifiez les fichiers et la sauvegarde, puis planifiez le redémarrage de Home Assistant quand vous pouvez contrôler la maison. |
| Un secret est parti sur GitHub | Arrêtez la synchronisation, révoquez ou remplacez immédiatement le secret auprès du service concerné, corrigez la source et examinez [le nettoyage de l’historique](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository). |

### Si vous avez commencé avec un dépôt vide

**Aucun essai de connexion effectué** — Ajoutez le README comme indiqué à l’étape 4.

**Un premier envoi a déjà échoué** — Le module peut avoir créé son propre historique local. Si ce dépôt vient d’être créé uniquement pour l’exercice et qu’il n’y a aucun travail local Git à préserver, utilisez un nouveau dépôt privé initialisé avec README, par exemple `home-assistant-chatgpt-2`. Gardez l’ancien dépôt. Arrêtez le module, retirez la clé de déploiement de l’ancien dépôt si elle lui était dédiée, puis enregistrez-la sur le nouveau avec écriture. Changez l’adresse SSH du module et redémarrez-le. Le changement d’adresse recrée la copie Git locale du module. Vérifiez la première sauvegarde avant de connecter ChatGPT au nouveau dépôt.

**Installation déjà utilisée ou travail à conserver** — Ne changez pas l’adresse, ne réinstallez pas le module et ne supprimez aucune branche. Faites une sauvegarde complète Home Assistant et demandez de l’aide pour comparer les historiques.

### Demander de l’aide sans exposer votre maison

Copiez ce modèle et remplissez seulement les champs utiles. Masquez vos identifiants, adresses, noms de personnes, URL privées et jetons. Ne joignez ni kit d’urgence, ni archive complète, ni clé privée.

```text
Étape du guide où je bloque :
Type et version de Home Assistant :
Version de Git Config Backup Fixed :
Dernier point de contrôle réussi :
Bouton utilisé et résultat attendu :
Message exact après masquage des informations privées :
Branche de sauvegarde et branche de proposition :
Ce que j’ai déjà essayé :
```

<a id="11-aide-memoire"></a>
## 11. Aide-mémoire

**Avant de poser une question** — Notez l’heure du problème, le nom de la règle et l’identifiant de l’entité. Lancez **Run Backup Now**. Vérifiez sur GitHub que la copie est récente. Demandez d’abord une explication.

**Avant d’appliquer une modification** — Conservez une sauvegarde complète, relisez chaque ligne modifiée, contrôlez **Pending**, puis testez le résultat sur place. Pour les serrures, le chauffage ou une alarme, commencez par une simulation avec une simple notification.

**Pour retrouver votre chemin** — [Guide rapide du module](README.md) · [Historique des versions](git-backup/CHANGELOG.md) · [Réglages disponibles](git-backup/config.yaml)

### Documentation officielle

- [Premier démarrage](https://www.home-assistant.io/getting-started/onboarding/) et [première automatisation](https://www.home-assistant.io/getting-started/automation/)
- [Interrupteur virtuel](https://www.home-assistant.io/integrations/input_boolean/) et [notification persistante](https://www.home-assistant.io/integrations/persistent_notification/)
- [Dépannage des automatisations](https://www.home-assistant.io/docs/automation/troubleshooting/) et [sauvegardes Home Assistant](https://www.home-assistant.io/common-tasks/general/backups/)
- [Premiers pas sur GitHub](https://docs.github.com/fr/repositories/creating-and-managing-repositories/quickstart-for-repositories) et [clés de déploiement](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/managing-deploy-keys)
- [Connecter GitHub à ChatGPT](https://help.openai.com/fr-fr/articles/11145903-connecting-github-to-chatgpt) et [utiliser Codex](https://developers.openai.com/codex/cloud/)
