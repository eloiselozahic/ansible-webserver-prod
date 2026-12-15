# Automatisation Linux & Déploiement Web avec Ansible

Projet d'automatisation infrastructure-as-code (IaC) permettant de provisionner et configurer un cluster de serveurs web sous Rocky Linux / RHEL.

## Architecture & Concepts mis en œuvre
- **Approche Agentless** via SSH et inventaire groupé (`inventory.ini`).
- **Modularité** : découpage en rôles réutilisables (`common` pour le socle système/utilisateurs, `nginx` pour la couche applicative).
- **Idempotence** : exécutions répétables sans effets de bord.
- **Templates dynamiques (Jinja2)** : génération des configurations Nginx et pages de statut à partir des *Ansible Facts* et variables d'inventaire.
- **Gestion intelligente des services** : rechargement à chaud de Nginx uniquement en cas de modification (`notify` / `handlers`).
- **Sécurité** : chiffrement des variables sensibles (mots de passe BDD, tokens API) via **Ansible Vault** et masquage des logs (`no_log: true`).

## Utilisation

```bash
# Vérification de la syntaxe
ansible-playbook --syntax-check site.yml

# Simulation (Dry-Run)
ansible-playbook --check site.yml --ask-vault-pass

# Déploiement en production
ansible-playbook site.yml --ask-vault-pass
```
