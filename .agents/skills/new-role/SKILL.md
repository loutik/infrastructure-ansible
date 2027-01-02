---
name: new-role
description: >-
  Créer un nouveau rôle Ansible et son playbook fin associé selon les conventions
  du dépôt (structure minimale, nommage, épinglage Renovate dans requirements.yml,
  validation ansible-lint et résumé pour Semaphore UI). Utiliser ce skill dès que
  l'utilisateur demande de créer, ajouter ou scaffolder un nouveau rôle ou playbook.
---

# Création d'un nouveau rôle Ansible

Appliquer toutes les règles de `AGENTS.md`, puis exécuter ces étapes dans l'ordre :

1. **Créer le rôle** dans `roles/<composant>/` en ne générant que les dossiers strictement nécessaires :
   - `tasks/main.yml` (obligatoire)
   - `defaults/main.yml` (uniquement si le rôle expose des variables `<composant>_*` avec valeurs par défaut sûres ; documenter les `vault_<composant>_*` attendues en commentaire uniquement si requis)
   - `handlers/main.yml` et `templates/*.j2` (uniquement si nécessaires)
2. **Créer le playbook fin** dans `playbooks/<verbe>_<composant>.yml` :
   - Cible un groupe NetBox (ou `all`/`localhost` uniquement pour un diagnostic transverse).
   - Appelle uniquement le rôle `<composant>` via `roles:` (zéro `tasks:` dans le playbook).
3. **Mettre à jour `requirements.yml`** si une nouvelle collection externe est utilisée (format Git + SHA 40 caractères récupéré via `git ls-remote --tags` + commentaire Renovate).
4. **Valider mécaniquement** sur les fichiers créés et corriger toute erreur ou warning :
   - `ansible-lint` (ou `ansible-lint --offline` en environnement hors-ligne)
   - `ansible-playbook --syntax-check -i localhost, playbooks/<verbe>_<composant>.yml`
5. **Restituer un résumé court** (sans recopier le code) contenant uniquement :
   - Les fichiers créés ou modifiés.
   - Les variables à ajouter dans les *Variable Groups* Semaphore UI (en distinguant Extra variables et Secrets `vault_*`).
   - Le nom suggéré du *Task Template* Semaphore (`[<Verbe>] <Cible>`).
