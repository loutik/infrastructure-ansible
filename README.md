# Infrastructure - Ansible

![Bannière Loutik](https://raw.githubusercontent.com/loutik/design-assets/main/banniere_loutik.png)

## Contexte

Ce dépôt centralise l’automatisation et la gestion de configuration de l’infrastructure **Loutik** avec **Ansible** (`ansible-core`).

Il permet de déployer, configurer et maintenir de manière idempotente et reproductible les machines virtuelles (VM) et conteneurs (CT) de l’infrastructure. L’inventaire est résolu dynamiquement depuis **NetBox** (`https://ipam.infra.loutik.fr`), utilisé comme source de vérité unique (*Single Source of Truth*), afin d’éliminer la dérive de configuration (*configuration drift*) et la maintenance d’inventaires statiques.

-----

## Structure du dépôt

L’organisation du dépôt suit la logique suivante :

```text
infrastructure-ansible/
├── .agents/
│   └── skills/                   # Skills réutilisables pour les assistants IA
├── .github/
│   ├── workflows/
│   │   └── fuseline.yml          # Pipeline CI (détection de secrets et lint Ansible)
│   ├── pull_request_template.md  # Modèle de Pull Request
│   └── renovate.json             # Automatisation des mises à jour de dépendances
├── inventories/
│   └── netbox.yml                # Configuration de l’inventaire dynamique NetBox
├── playbooks/                    # Playbooks d’orchestration Ansible
├── roles/                        # Rôles Ansible réutilisables
├── .ansible-lint                 # Configuration ansible-lint (profil production)
├── .gitignore                    # Fichiers et dossiers exclus du suivi Git
├── AGENTS.md                     # Consignes et conventions projet pour les agents IA
├── ansible.cfg                   # Configuration locale d’Ansible
├── LICENSE.md                    # Licence du projet (CC BY-SA 4.0)
├── README.md                     # Documentation du dépôt
├── requirements-dev.txt          # Dépendances de développement (ansible-lint)
├── requirements.txt              # Dépendances Python d’exécution (ansible-core, pynetbox)
└── requirements.yml              # Collections Ansible épinglées par commit SHA
```

- **`.agents/`** : Contient les skills réutilisables (`skills/<nom>/SKILL.md`) guidant les assistants IA sur les procédures récurrentes du dépôt (ex. création d’un nouveau rôle).
- **`.github/`** : Contient le modèle de Pull Request, la configuration Renovate (avec gestionnaire personnalisé pour `requirements.yml`) et le workflow CI `fuseline.yml` assurant la détection de secrets et le linting Ansible.
- **`inventories/netbox.yml`** : Source d’inventaire dynamique basée sur le plugin `netbox.netbox.nb_inventory`. Filtre les hôtes actifs portant le tag `ansible`, les regroupe par `device_roles`, `platforms` et `tags`, et crée les groupes `type_ct` (`-ct-`) et `type_vm` (`-vm-`).
- **`playbooks/`** : Playbooks Ansible décrivant les opérations de configuration et de maintenance à appliquer sur l’infrastructure.
- **`roles/`** : Rôles Ansible modulaires et réutilisables appelés par les playbooks.
- **`.ansible-lint`** : Règles de linting en profil `production`, excluant `.venv/`, `.ansible/`, `.github/` et `.agents/`.
- **`AGENTS.md`** : Source de vérité des conventions Ansible, règles d’architecture et garde-fous pour les assistants IA.
- **`ansible.cfg`** : Configuration locale d’Ansible (inventaire par défaut, chemins locaux des rôles et collections, affichage YAML, multiplexage SSH, vérification des clés hôtes).
- **`requirements.txt`** : Dépendances Python verrouillées nécessaires à l’exécution (`ansible-core`, `pynetbox`, `requests`, `pytz`).
- **`requirements-dev.txt`** : Dépendances complémentaires pour le développement local (inclut `requirements.txt` et `ansible-lint`).
- **`requirements.yml`** : Collections Ansible externes (dont `netbox.netbox`), épinglées sur un commit SHA précis.

-----

## Utilisation d’Ansible

### 1. Cloner le dépôt localement

```bash
git clone https://github.com/loutik/infrastructure-ansible.git
cd infrastructure-ansible
```

### 2. Préparer l’environnement virtuel Python

Créer un environnement virtuel isolé et installer les dépendances d’exécution (ou de développement pour disposer de `ansible-lint` en local) :

```bash
python3 -m venv .venv
source .venv/bin/activate

# Exécution uniquement
pip install -r requirements.txt

# Développement et linting local
pip install -r requirements-dev.txt
```

### 3. Installer les collections Ansible

Installer les collections définies dans `requirements.yml` dans le répertoire local `./.ansible/collections` (configuré dans `ansible.cfg`) :

```bash
ansible-galaxy collection install -r requirements.yml
```

### 4. Exporter le token d’API NetBox

Renseigner un token d’API NetBox (lecture seule) dans la variable d’environnement `NETBOX_TOKEN` pour autoriser la résolution de l’inventaire dynamique :

```bash
export NETBOX_TOKEN="<votre_token_netbox>"
```

### 5. Vérifier l’inventaire dynamique

Contrôler la connexion à NetBox et la génération des groupes d’hôtes (`type_vm`, `type_ct`, rôles, plateformes, tags) :

```bash
ansible-inventory --graph
```

### 6. Exécuter un playbook

Toujours simuler l’exécution en mode *dry-run* (`--check --diff`) et restreindre le périmètre avec `--limit` avant d’appliquer les changements :

```bash
ansible-playbook playbooks/<playbook>.yml --check --diff --limit <groupe_ou_hote>
ansible-playbook playbooks/<playbook>.yml --limit <groupe_ou_hote>
```

-----

## Bonnes pratiques et sécurité

1. **Gestion des secrets** : Ne jamais commiter de secrets, clés privées, fichiers `.env`, mots de passe ou tokens (`NETBOX_TOKEN`). Les variables sensibles doivent être injectées par l’environnement ou chiffrées via Ansible Vault. Le workflow CI `fuseline.yml` vérifie automatiquement l’absence de fuite de secrets à chaque push et Pull Request.
2. **Simulation et ciblage systématiques** : Privilégier l’exécution avec `--check --diff` et `--limit` avant tout déploiement global afin de valider l’idempotence et limiter le rayon d’impact.
3. **Verrouillage des dépendances** : Maintenir les versions figées dans `requirements.txt` / `requirements-dev.txt` et les collections épinglées par commit SHA dans `requirements.yml` (mises à jour gérées par Renovate) pour garantir la reproductibilité et sécuriser la chaîne d’approvisionnement.
4. **Intégrité réseau et SSH** : Conserver la validation TLS de l’API NetBox (`validate_certs: true`) ainsi que la vérification des clés hôtes SSH (`host_key_checking = True` avec `StrictHostKeyChecking=accept-new`).
5. **Contrôle qualité avant Pull Request** : Valider localement les playbooks et la conformité au profil `production` défini dans `.ansible-lint` avant d’ouvrir une Pull Request (vérifié automatiquement en CI par `lint-ansible`) :

```bash
ansible-lint
ansible-playbook --syntax-check playbooks/<playbook>.yml
```

-----

## 👨‍💻 Mainteneurs

- **Louis MEDO** | [LinkedIn](https://www.linkedin.com/in/louismedo/) | [Portfolio](https://louis.loutik.fr/) | [GitHub](https://github.com/FireToak) | [louis.medo@loutik.fr](mailto:louis.medo@loutik.fr)

-----

<div align="center">
<br>
<small><i>Dernière mise à jour : 30 décembre 2026</i></small>
</div>
