# TP2 - Configuration standard des serveurs d'application Scénova

Ce dépôt contient la configuration de référence (Infrastructure as Code) des serveurs d'application Linux de Scénova.

## Structure du dépôt
- `inventory.ini` : Inventaire des serveurs cibles (`[app_servers]`)
- `site.yml` : Playbook principal (paquets, utilisateur admin + clé SSH, UFW, Chrony/timezone, Nginx reverse proxy, durcissement SSH)

## Prérequis
- Ansible >= 2.15 installé sur le poste de contrôle
- Accès SSH par clé configuré vers les serveurs cibles avec privilèges `sudo`

## Utilisation
1. Tester la connectivité :
   `ansible all -i inventory.ini -m ping`
2. Vérifier les écarts sans appliquer (dry-run) :
   `ansible-playbook -i inventory.ini site.yml -K --check --diff`
3. Appliquer la configuration standard :
   `ansible-playbook -i inventory.ini site.yml -K`
