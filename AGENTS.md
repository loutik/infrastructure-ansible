# AGENTS.md — Infrastructure Ansible

## Philosophie SRE (KISS & YAGNI)

- **Minimalisme strict** : zéro suringénierie, zéro abstraction inutile, zéro généralisation prématurée.
- **Structure épurée** : ne créer dans un rôle que les dossiers réellement utilisés (`tasks/`, `defaults/`, et `handlers/` ou `templates/` uniquement si nécessaires). Ne jamais générer de dossiers vides (`files/`, `vars/`, `meta/`, `tests/`).
- **Modules natifs d'abord** : privilégier les modules idempotents (`ansible.builtin.*`, `ansible.posix.*`) plutôt que `shell` ou `command`. Si `command`/`shell` est inévitable, garantir l'idempotence (`creates`, `removes` ou `changed_when`).

## Architecture & Exécution

- **Playbooks fins uniquement** : interdiction d'écrire des `tasks:` dans `playbooks/*.yml`. Un playbook cible un groupe NetBox (`all` ou `localhost` tolérés uniquement pour les playbooks de diagnostic/recette transverses) et appelle uniquement des `roles:`.
- **Idempotence** : chaque rôle doit être rejouable sans erreur (`changed=0` au 2e run) et utiliser des `handlers` pour les redémarrages ou rechargements de services.
- **Orchestration (Semaphore UI)** : exécution pilotée par Semaphore UI. Zéro secret, token, mot de passe, fichier chiffré `ansible-vault` ou chemin de clé SSH locale dans Git (tout est injecté via *Variable Groups* et *Key Store*).
- **Dépendances** : interdiction d'utiliser Ansible Galaxy. Déclarer toute nouvelle collection dans `requirements.yml` uniquement en `type: git`, épinglée sur un **commit SHA complet (40 caractères)** et en respectant exactement le format de commentaire Renovate déjà présent dans le fichier :

  ```yaml
  collections:
    # renovate: datasource=github-tags depName=<org>/<repo>
    - name: https://github.com/<org>/<repo>.git
      type: git
      version: <commit_sha_40_chars> # <tag_semver>
  ```

  **Ne jamais inventer un hash** : récupérer le SHA exact du dernier tag stable via `git ls-remote --tags <url_du_depot>` (utiliser la ligne terminée par `^{}` si le tag est annoté).

## Sécurité & Garde-fous d'exécution

- **Aucune exécution destructive autonome** : ne jamais lancer `ansible-playbook` en mode appliqué (sans `--check --diff`) sur l'infrastructure sans confirmation explicite de l'utilisateur.
- **Confidentialité des secrets** : ne jamais lire, afficher ou journaliser de secrets (`NETBOX_TOKEN`, fichiers `.env`, clés SSH).

## Conventions de nommage

- **Identifiants techniques** (fichiers, dossiers, rôles, variables, tags) : `snake_case`, anglais technique, extension `.yml` uniquement (jamais `.yaml`).
- **Libellés humains** (`name:` des plays/tâches et commentaires) : français, concis et descriptif.
- **Playbooks** : `<verbe>_<cible>.yml` — verbes autorisés : `bootstrap`, `deploy`, `update`, `backup`, `restore`, `check`, `remove` (exception : `site.yml`). Jamais d'environnement (`_prd`, `_dev`) dans le nom.
- **Rôles** : `<composant>` sans verbe (ex. `base_debian`, `teleport_agent`). Préfixe `check_` toléré uniquement pour les rôles de diagnostic/recette (ex. `check_inventory`, `check_connectivity`).
- **Variables** :
  - `<role>_<nom>` dans `roles/<role>/defaults/main.yml`
  - `loutik_<nom>` pour les variables globales
  - `vault_<role>_<nom>` : convention de nommage pour les secrets injectés par Semaphore UI (jamais de valeur en dur ni de fichier chiffré dans Git)

## Standards de code

- **FQCN obligatoires** : toujours utiliser le nom complet des modules (`ansible.builtin.apt`, `ansible.builtin.template`, etc.).
- **Inventaire NetBox** : cibler les groupes dynamiques générés par `inventories/netbox.yml` (`device_roles_*`, `platforms_*`, `tags_*`, `type_ct`, `type_vm`), jamais d'IP en dur ni de parsing de `inventory_hostname`. NetBox est la source de vérité unique : vérifier les groupes actifs via `ansible-inventory --graph` (exemples courants : `device_roles_{bst,db,dns,ipam,k3sc,k3sw,padm,pki}`, `platforms_debian13`, `tags_ansible`).
- **En-têtes** :
  - Fichiers Ansible (`.yml`) : **aucun** bloc commentaire d'en-tête (auteur/date/objectif).
  - Templates de configuration (`.j2`) : **ajouter** en haut du fichier (quand le format le permet) :

    ```text
    # ---
    # ⚠️ Fichier géré dynamiquement par Ansible.
    # ⚠️ Toute modification manuelle sera écrasée.
    # ---
    ```

- **Validation obligatoire** : après toute modification, exécuter `ansible-lint` (ou `ansible-lint --offline` en environnement hors-ligne/sandbox) et `ansible-playbook --syntax-check -i localhost, <playbook>` sur les playbooks touchés, puis corriger toutes les erreurs/warnings avant de conclure.

## Skills

- Création d'un nouveau rôle + playbook : utiliser le skill `new-role` (`.agents/skills/new-role/SKILL.md`).
