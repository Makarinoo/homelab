# Homelab

Trois mini-PC de récupération dans un rack 10 pouces, réunis en cluster Proxmox. Ils font tourner mes
services du quotidien et mon [lab SOC / Active Directory](https://github.com/Makarinoo/soc-ad-lab).

> **Par :** Makarin0. Ce dépôt est le journal d'avancement du rack, mis à jour au fil du montage.

![Le rack le 17 décembre 2026](photos/2026-12-17-rack-annote.jpg)

## Le rack aujourd'hui

De haut en bas :

| Emplacement | Matériel | Rôle |
|---|---|---|
| Dessus | Box SFR | Routeur, accès Internet |
| Étagère | Intel NUC7i7BNH (`pve3`) | Troisième voix du quorum, supervision, DNS filtrant, mots de passe |
| Support mini-PC, en haut | HP EliteDesk 800 G4 Mini (`pve2`) | Lab SOC / AD |
| Support mini-PC, en bas | HP EliteDesk 705 G4 (`pve`) | Services permanents, sauvegardes |
| Bas | Libre | Réservé au switch manageable et à l'onduleur |

## Les nœuds

| Nœud | Machine | CPU | RAM | Stockage | Rôle |
|---|---|---|---|---|---|
| `pve` (192.168.0.200) | HP EliteDesk 705 G4 DM | Ryzen 5 2400GE, 4 cœurs / 8 threads | 32 Go | NVMe 256 Go + disque dur 500 Go | Services permanents, serveur de sauvegarde |
| `pve2` (192.168.0.202) | HP EliteDesk 800 G4 Mini | Core i5-8500, 6 cœurs | 64 Go | NVMe 256 Go + NVMe 1 To | Lab SOC / AD (10 VM) |
| `pve3` (192.168.0.203) | Intel NUC7i7BNH | Core i7-7567U, 2 cœurs / 4 threads | 16 Go | NVMe 500 Go | Troisième voix du quorum, supervision (Uptime Kuma, Beszel), DNS filtrant (AdGuard Home), gestionnaire de mots de passe (Vaultwarden) |

- **Cluster `homelab`** : Proxmox VE 9.3.1 sur les trois nœuds. Avec trois voix et un quorum à deux, un
  nœud peut tomber sans bloquer les deux autres.
- **Sauvegardes** : Proxmox Backup Server, incrémental et dédupliqué, une tâche chaque nuit.
- **Accès distant** : VPN maillé (Tailscale), aucun port ouvert sur la box.
- **Supervision** : Uptime Kuma teste chaque minute les nœuds et les services ; Beszel suit le CPU, la
  RAM, les disques et les températures des trois nœuds. Les deux envoient leurs alertes sur mon
  téléphone (ntfy).
- **Détection** : un agent Wazuh sur chaque hyperviseur remonte les connexions SSH, `sudo` et les
  actions Proxmox au SIEM du lab, ainsi qu'un audit CIS Debian 13.
- **DNS filtrant** : AdGuard Home bloque les pubs et les traqueurs pour tous les appareils du VPN, avec
  des requêtes chiffrées vers l'amont (DNS over HTTPS).
- **Lab isolé** : le réseau du lab ne touche aucune carte physique et passe entièrement par un pare-feu
  OPNsense.

## Services

### `pve` : services permanents

| ID | Service | Rôle |
|---|---|---|
| CT 150 | Nextcloud | Cloud personnel, joignable uniquement par le VPN |
| CT 160 | Tableau de bord des agents | Suivi de mes agents IA et de leurs tâches |
| CT 170 | Bots Discord | Alertes CTF de mon équipe, veilles d'annonces |
| CT 180 | Proxmox Backup Server | Sauvegardes nocturnes de tout le cluster, incrémentales et dédupliquées |
| CT 200 | Jellyfin | Serveur multimédia, transcodage matériel sur l'iGPU Radeon Vega |
| CT 201 | Radarr, Sonarr, Prowlarr, Bazarr, qBittorrent | Gestion de la médiathèque et des sous-titres |
| CT 202 | GitLab CE | Forge Git privée, joignable uniquement par le VPN |
| VM 210 | Sandbox de rétro-ingénierie | Debian isolée (Internet seulement) pour analyser des binaires, allumée à la demande |
| VM 220 | Poste forensic | Windows 11 et environ 75 outils DFIR sur un réseau isolé, allumé à la demande |

### `pve2` : lab SOC / Active Directory

Dix VM derrière un pare-feu, détaillées dans le dépôt [soc-ad-lab](https://github.com/Makarinoo/soc-ad-lab).

| ID | VM | Rôle |
|---|---|---|
| 100 | OPNsense | Pare-feu et passerelle du lab |
| 110, 111 | DC01, DC02 | Contrôleurs de domaine `ad.lab.internal` |
| 112 | SRV01 | Autorité de certification d'entreprise (AD CS) |
| 120 | Wazuh | SIEM |
| 121 | SENSOR01 | Sonde réseau Suricata et Zeek |
| 122 | THEHIVE01 | Gestion des incidents (TheHive, Cortex) |
| 130 | Kali | Machine d'attaque, allumée à la demande |
| 140, 141 | CLIENT01, CLIENT02 | Postes Windows 11 instrumentés par Sysmon |

### `pve3` : supervision et services légers

| ID | Service | Rôle |
|---|---|---|
| CT 300 | Uptime Kuma | Teste chaque minute les nœuds et les services, alerte sur mon téléphone (ntfy) |
| CT 301 | AdGuard Home | DNS filtrant de tout le VPN (pubs, traqueurs), DNS over HTTPS vers l'amont |
| CT 302 | Beszel | CPU, RAM, disques et températures des trois nœuds, alertes ntfy |
| CT 303 | Vaultwarden | Gestionnaire de mots de passe compatible Bitwarden, VPN et HTTPS uniquement |
| CT 304 | Homepage | Page d'accueil du homelab : une tuile par service, avec des chiffres en direct lus en lecture seule |

## Journal

| Date | Étape |
|---|---|
| 15/09/2026 | Proxmox VE sur l'EliteDesk 705 G4 et premier lab SOC / AD |
| 06/11/2026 | Second nœud (EliteDesk 800 G4 Mini, 64 Go), création du cluster `homelab`, lab déplacé dessus, Proxmox Backup Server |
| 18/11/2026 | SSD NVMe 1 To dans `pve2` pour les disques du lab |
| 04/12/2026 | Lab étendu à 10 VM : second contrôleur de domaine, PKI, sonde réseau, TheHive |
| 16/12/2026 | Achat du rack 10 pouces |
| 17/12/2026 | Troisième nœud (NUC7i7BNH, issu d'un don de matériel décommissionné) : quorum à trois voix. Tout le cluster passe en 9.3.1, un nœud à la fois, sans perdre le quorum. Les trois machines entrent dans le rack. Premiers services sur `pve3` : supervision (Uptime Kuma, Beszel), DNS filtrant (AdGuard Home), Vaultwarden ; agents Wazuh sur les trois hyperviseurs |

## Prochaines étapes

- [ ] **Switch manageable** dans le bas du rack, avec VLAN 802.1Q et port miroir, pour relier le réseau
  du lab entre les nœuds et alimenter la sonde réseau
- [ ] **Onduleur** USB et NUT, pour éteindre proprement les nœuds en cas de coupure
- [ ] **Câblage** : câbles courts et souples, rangés
- [ ] **Copie des sauvegardes** hors du premier nœud (règle 3-2-1)
- [x] **Premiers services** sur `pve3` : supervision, DNS filtrant, gestionnaire de mots de passe
- [ ] **Alertes Wazuh** sur les échecs de connexion à l'interface web Proxmox (règle maison)
