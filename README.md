# homelab-iac

> Infrastructure as Code pour homelab personnel — Ansible + Docker Compose + Grafana + Prometheus + WireGuard

[![Ansible](https://img.shields.io/badge/Ansible-2.15+-red?logo=ansible)](https://docs.ansible.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Stack déployée

| Composant | Rôle | Port |
|---|---|---|
| **WireGuard** | VPN mesh entre tous les hôtes | 51820/udp |
| **Prometheus** | Collecte des métriques | 9090 |
| **Node Exporter** | Métriques système (CPU, RAM, disk) | 9100 |
| **cAdvisor** | Métriques containers Docker | 8080 |
| **Alertmanager** | Routage des alertes | 9093 |
| **Loki** | Agrégation des logs | 3100 |
| **Promtail** | Collecteur de logs → Loki | — |
| **Grafana** | Dashboards & visualisation | 3000 |

## Prérequis

Sur ta machine Parrot OS (nœud de contrôle) :

```bash
pip install ansible --break-system-packages
ansible-galaxy collection install community.docker
```

Sur chaque hôte distant :
- Ubuntu 22.04 / Raspberry Pi OS
- Accès SSH avec clé (`~/.ssh/homelab_ed25519`)
- Utilisateur `joma` avec sudo sans mot de passe

## Démarrage rapide

```bash
# 1. Cloner le repo
git clone https://github.com/TON_USERNAME/homelab-iac.git
cd homelab-iac

# 2. Adapter les IPs dans inventory/hosts.yml
nano inventory/hosts.yml

# 3. Tester la connexion aux hôtes
ansible all -m ping

# 4. Déploiement complet (base + Docker + WireGuard + monitoring)
ansible-playbook playbooks/site.yml

# 5. Monitoring seul
ansible-playbook playbooks/monitoring.yml

# 6. WireGuard seul
ansible-playbook playbooks/vpn.yml
```

## Commandes utiles

```bash
# Voir l'état du VPN sur un hôte
ansible server-main -m command -a "wg show"

# Redémarrer le stack monitoring
ansible server-main -m community.docker.docker_compose_v2 \
  -a "project_src=/opt/monitoring state=restarted" --become

# Vérifier les alertes actives
curl http://10.0.0.1:9093/api/v2/alerts | jq

# Tester la connectivité WireGuard
ansible all -m command -a "ping -c 2 10.0.0.1"
```

## Dashboards Grafana recommandés

Une fois Grafana démarré sur `http://10.0.0.1:3000` :

1. **Node Exporter Full** → importer l'ID `1860`
2. **Docker cAdvisor** → importer l'ID `14282`
3. **Loki logs** → créer manuellement via Explore

## Structure du repo

```
homelab-iac/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml              ← IPs et rôles WireGuard
│   └── group_vars/
│       ├── all.yml            ← variables globales
│       └── vault.yml.example  ← secrets (à chiffrer)
├── roles/
│   ├── common/                ← packages, UFW, fail2ban
│   ├── docker/                ← Docker Engine + Compose
│   ├── wireguard/             ← VPN mesh (génération de clés + config)
│   └── monitoring/            ← déploiement du stack Docker Compose
├── playbooks/
│   ├── site.yml               ← tout déployer
│   ├── monitoring.yml
│   └── vpn.yml
└── compose/
    └── monitoring/
        ├── docker-compose.yml
        ├── prometheus.yml
        ├── alert.rules.yml    ← alertes CPU, RAM, disk, reboot
        ├── alertmanager.yml
        └── grafana/
            └── provisioning/  ← datasources préconfigurées
```

## Licence

INSI — Joma Alfred Moustaki
