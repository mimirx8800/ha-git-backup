# Git Config Backup Fixed pour Home Assistant

> **Vous commencez aujourd’hui ?** [Suivez le tutoriel pas à pas](DEBUTER.md) pour créer une première automatisation sans matériel, la retrouver sur GitHub puis la faire expliquer par ChatGPT. Le guide inclut un exercice facultatif avec Codex et une procédure de retour en arrière.

Cette application sauvegarde une sélection de fichiers de Home Assistant dans **votre dépôt GitHub privé**. Vous pouvez ensuite demander à ChatGPT de les analyser. Avec Codex, vous pouvez aussi préparer une modification et choisir quand l’appliquer depuis Home Assistant.

**Vous voulez simplement des sauvegardes ?** Arrêtez-vous à l’étape 3. ChatGPT et Codex sont facultatifs.

[![Ajouter le dépôt dans Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmimirx8800%2Fha-git-backup)

## 1. Installer l’application

Il vous faut un compte GitHub et un accès administrateur à Home Assistant OS. Si vous utilisez Home Assistant Container, cette procédure avec la boutique d’applications ne s’applique pas.

1. Cliquez sur le bouton ci-dessus ou ouvrez **Paramètres → Applications → Installer une application → ⋮ → Dépôts**. Selon la version, le menu peut s’appeler **Modules complémentaires**.
2. Ajoutez cette adresse si elle n’est pas déjà renseignée.

   ```text
   https://github.com/mimirx8800/ha-git-backup
   ```

3. Recherchez **Git Config Backup Fixed** et cliquez sur **Installer**. Vérifiez la présence du mot **Fixed** pour retrouver les fonctions de déploiement décrites ici.

| Adresse | Où l’utiliser |
| --- | --- |
| `https://github.com/mimirx8800/ha-git-backup` | Dans la boutique Home Assistant pour installer l’application publique |
| `git@github.com:VOTRE_PSEUDO/home-assistant-chatgpt.git` | Dans l’option `repository_url` pour enregistrer vos fichiers dans votre compte GitHub |

Chaque foyer utilise son propre dépôt privé et sa propre clé. Vous n’avez besoin d’aucun accès au compte du développeur.

## 2. Relier Home Assistant à votre dépôt privé

1. Sur [GitHub](https://github.com/new), créez un dépôt nommé `home-assistant-chatgpt`. Sélectionnez **Private**. Activez **Add README** pour initialiser la branche `main` avant le premier envoi. Vérifiez son nom dans **Code**. Si la branche porte un autre nom, utilisez-le à la place de `main` dans ce guide. [Déjà tenté un envoi sur un dépôt vide ?](DEBUTER.md#10-depannage)
2. Dans l’onglet **Configuration** de l’application, activez `auto_generate_ssh_key`. Laissez `repository_url`, `ssh_key`, `username` et `password` vides. Enregistrez, puis démarrez l’application.
3. Cliquez sur **Ouvrir l’interface Web**. Le message d’attente d’une adresse de dépôt est normal. Copiez toute la ligne **SSH Public Key**, qui commence par `ssh-ed25519`.
4. Dans **votre dépôt privé** sur GitHub, ouvrez **Settings → Deploy keys → Add deploy key**. Donnez-lui le nom `Home Assistant`, collez la clé publique, cochez **Allow write access**, puis validez. Cette clé permet à Home Assistant d’écrire dans ce seul dépôt.
5. Avant de renseigner l’adresse du dépôt, vérifiez les données qui partiront à l’étape suivante.

> [!IMPORTANT]
> Les fichiers `secrets.yaml`, le dossier `.storage`, les bases de données et les journaux habituels sont exclus. Un mot de passe, un jeton ou une URL privée écrits directement dans un fichier YAML peuvent toutefois être envoyés. Utilisez [!secret](https://www.home-assistant.io/docs/configuration/secrets/) lorsque c’est possible et complétez `exclude_patterns` si nécessaire. Ne partagez jamais votre clé SSH privée.
>
> L’application génère aussi des diagnostics filtrés dans `debug/`. Les noms des entités, leurs états et leur historique peuvent révéler vos habitudes. Tenez-en compte avant d’autoriser un tiers à consulter le dépôt.

## 3. Vérifier la première sauvegarde

Dans **Configuration**, modifiez uniquement les options ci-dessous en conservant les autres réglages, notamment les exclusions. Remplacez `VOTRE_PSEUDO` par votre identifiant GitHub.

```yaml
repository_url: "git@github.com:VOTRE_PSEUDO/home-assistant-chatgpt.git"
branch: main
auto_generate_ssh_key: true
backup_interval_hours: 24
backup_on_start: false
watch_realtime: false
deploy_enabled: false
```

Enregistrez et redémarrez l’application. Ouvrez son interface Web et cliquez sur **Run Backup Now**. Sur GitHub, actualisez la branche **main** de votre dépôt privé. Vérifiez la date du dernier commit, la présence de `configuration.yaml` et l’absence de `secrets.yaml`. Inspectez également le contenu de `debug/`.

La sauvegarde est programmée toutes les 24 heures. Pour suivre les modifications de fichiers plus rapidement, activez `watch_realtime`. Pour obtenir des diagnostics récents avant une question, relancez **Run Backup Now**.

**Gardez vos sauvegardes complètes Home Assistant.** Git conserve ici une sélection de fichiers. Il manque notamment les intégrations configurées dans `.storage`, les secrets, les composants personnalisés et la base de données.

## 4. Demander une analyse à ChatGPT

Dans les paramètres de ChatGPT, recherchez **GitHub** dans les applications ou plugins, connectez votre compte et limitez l’accès au dépôt privé `home-assistant-chatgpt`. La disponibilité dépend de votre offre et du mode utilisé.

Pour tester la lecture, envoyez cette demande en remplaçant le pseudo.

> Dans mon dépôt GitHub VOTRE_PSEUDO/home-assistant-chatgpt, lis la branche main. Indique la date de la dernière sauvegarde, puis explique comment mes automatisations sont chargées à partir de configuration.yaml. Cite les fichiers consultés. Ne modifie rien.

Pour un diagnostic, précisez l’heure du problème et l’entité concernée. Selon les données disponibles, ChatGPT peut consulter `debug/states.yaml`, `debug/health.yaml`, `debug/changes.yaml`, `debug/history_24h.yaml`, `debug/inventory.yaml` et `debug/config_check.yaml`. Ces fichiers décrivent la situation lors de la sauvegarde. La connexion GitHub ne donne aucun contrôle direct sur vos appareils.

## 5. Tester une modification avec Codex

Le connecteur GitHub de ChatGPT permet la lecture. Pour publier des changements, [connectez Codex](https://developers.openai.com/codex/) à votre dépôt privé avec les droits d’écriture nécessaires.

| Branche | Rôle |
| --- | --- |
| `main` | Copie de la configuration de Home Assistant. La sauvegarde suivante peut remplacer les modifications faites directement sur GitHub. |
| `chatgpt-changes` | Proposition à examiner dans Home Assistant. Ne fusionnez pas cette branche dans `main`. |

Créez d’abord une sauvegarde complète de Home Assistant, puis lancez **Run Backup Now**. Si `scripts.yaml` existe à la racine et que la branche de proposition n’existe pas encore, essayez cette demande dans Codex.

> Dans mon dépôt privé, crée la branche chatgpt-changes à partir du dernier commit de main. Ajoute uniquement le commentaire « # Test de liaison GitHub » à la fin de scripts.yaml, sur une nouvelle ligne. Conserve tout le reste à l’identique. Montre-moi la différence et publie le commit sur chatgpt-changes sans fusionner dans main. Si la branche existe déjà ou si le fichier manque, arrête-toi et préviens-moi.

Sur GitHub, vérifiez que la seule différence est ce commentaire. Dans l’application, réglez les options suivantes, enregistrez et redémarrez l’application.

```yaml
deploy_enabled: true
deploy_branch: chatgpt-changes
deploy_require_config_check: true
deploy_auto_reload: true
```

1. Dans l’interface Web, cliquez sur **Preview changes**. La liste **Pending** doit contenir uniquement `scripts.yaml`. Relisez le détail des lignes modifiées sur GitHub.
2. Si tout correspond, cliquez sur **Apply ChatGPT changes** et confirmez. L’application effectue une nouvelle sauvegarde et vérifie les conflits. Si Home Assistant rejette la configuration lors du contrôle, l’application restaure les copies précédentes.
3. Vérifiez le statut, puis la présence du commentaire dans `scripts.yaml` sur Home Assistant et dans la sauvegarde sur `main`. Vous pouvez désactiver `deploy_enabled` après ce test.

Pour chaque nouvelle proposition, repartez de la dernière sauvegarde de `main`. Si une ancienne branche contient encore du travail, conservez-la et choisissez un nouveau nom dans Codex et dans `deploy_branch`.

### Quels fichiers peut-on appliquer ?

Seuls quatre fichiers situés à la racine sont acceptés. Les suppressions et les autres chemins, y compris `packages/` et `debug/`, sont refusés.

| Fichiers modifiés | Après validation |
| --- | --- |
| `automations.yaml`, `scripts.yaml`, `scenes.yaml` | Rechargement des éléments concernés si `deploy_auto_reload` est activé |
| `configuration.yaml`, seul ou avec d’autres fichiers autorisés | Contrôle obligatoire et **redémarrage manuel de Home Assistant** si le statut indique `restart_required`. Aucun rechargement à chaud dans ce cas. |

Un contrôle YAML réussi ne garantit pas le comportement d’une automatisation. Vérifiez ses déclencheurs, ses conditions et ses actions avant de l’appliquer.

## Dépannage

| Symptôme | Vérification |
| --- | --- |
| `Could not fetch the remote backup branch` | Vérifiez que le dépôt est initialisé et que la branche existe. [Voir le dépannage](DEBUTER.md#10-depannage). |
| Pas de clé publique | Activez `auto_generate_ssh_key`, laissez l’adresse vide au premier démarrage et redémarrez l’application. Une adresse HTTPS désactive la configuration SSH. |
| `Permission denied (publickey)` ou échec d’envoi | Comparez la clé affichée avec celle du dépôt privé. Vérifiez **Allow write access**, le pseudo et l’adresse SSH. |
| ChatGPT ne trouve pas les fichiers | Vérifiez que le premier envoi a réussi sur `main` et que le bon compte GitHub a autorisé ce dépôt privé. |
| `Deploy branch does not exist` | Vérifiez sur GitHub que Codex a publié la branche dans le bon dépôt et que son nom correspond à `deploy_branch`. |
| Conflit après une modification locale | Sauvegardez à nouveau, puis faites reprendre la proposition depuis le dernier `main`. Relisez les différences avant de confirmer. |
| Le déploiement échoue | Consultez le journal de l’application et le résultat du contrôle de configuration. Corrigez la cause avant de réessayer. |

## Références

- [Historique des versions](git-backup/CHANGELOG.md)
- [Options et valeurs par défaut de cette version](git-backup/config.yaml)
- [Clés de déploiement GitHub](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/managing-deploy-keys)
- [Connexion de GitHub à ChatGPT](https://help.openai.com/fr-fr/articles/11145903-connecting-github-to-chatgpt)

Cette version dérive du [projet de Stefan Schimanski](https://github.com/sttts/ha-git-backup), sous licence Apache 2.0.
