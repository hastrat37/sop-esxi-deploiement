# 🧾 SOP Technique — Déploiement d’un Serveur VMware ESXi

**Titre** : Procédure de déploiement d’un hôte VMware ESXi  
**Version** : 1.0  
**Auteur** : Serge Adouaka Ngoimale  
**Date de création** : 22/09/2025  
**Contexte** : Déploiement d’un hyperviseur ESXi pour virtualisation d’infrastructure dans un environnement PME/TPE ou lab technique.

---

## 🎯 Objectif

Décrire les étapes techniques nécessaires à l’installation, la configuration initiale et la sécurisation d’un serveur VMware ESXi, afin d’assurer un environnement de virtualisation stable et sécurisé.

---

## 🧰 Prérequis

| Élément                | Détail                                                                 |
|------------------------|------------------------------------------------------------------------|
| Matériel compatible     | Serveur physique validé via [VMware Compatibility Guide](https://www.vmware.com/resources/compatibility/search.php) |
| Image ISO ESXi         | Téléchargée depuis [support.broadcom.com](https://support.broadcom.com) |
| Outil USB bootable     | Rufus ou balenaEtcher                                                  |
| Connexion réseau       | IP statique, accès DNS et passerelle                                   |
| Accès administrateur   | BIOS/UEFI, console physique ou iLO/iDRAC                               |

---

## 🖥️ Étapes de déploiement

### 1. Création du média d’installation
- Télécharger l’ISO ESXi (ex. ESXi 8.0)
- Créer une clé USB bootable avec Rufus (MBR ou GPT selon BIOS/UEFI)

### 2. Installation sur le serveur
- Insérer la clé USB et démarrer le serveur en mode boot USB
- Sélectionner le disque cible pour l’installation
- Définir le mot de passe root
- Redémarrer le serveur à la fin de l’installation

### 3. Configuration initiale via DCUI
- Accéder à la console DCUI
- Configurer les paramètres réseau :
  - IP statique
  - Passerelle
  - DNS
- Activer SSH et Shell distant si requis

### 4. Accès à l’interface web
- Depuis un navigateur : `https://<IP_ESXi>`
- Se connecter avec le compte root
- Vérifier la connectivité réseau et l’accès aux services

---

## 🧱 Post-installation

### Création de machines virtuelles
- Téléverser les ISOs nécessaires (Windows, Linux…)
- Créer les VMs avec les ressources adaptées (CPU, RAM, disque)
- Configurer les options de démarrage, snapshots et réseau

### Sécurisation
- Modifier le mot de passe root
- Créer des comptes utilisateurs avec rôles spécifiques
- Désactiver les services non utilisés (Shell, SSH si non requis)
- Sauvegarder la configuration avec `vicfg-cfgbackup` ou via l’interface web

---

## 🧩 Intégration vCenter (optionnelle)
- Déployer vCenter Server Appliance (VCSA)
- Ajouter l’hôte ESXi au vCenter
- Configurer les clusters, DRS, HA, vMotion

---

## 📦 Documentation et sauvegarde

- Archiver :
  - Fichier de configuration
  - Mot de passe root (dans un coffre-fort sécurisé)
  - Inventaire des VMs

- Documenter :
  - Adresse IP de l’hôte
  - Version d’ESXi
  - Date d’installation et de mise à jour

---

## 🔁 Maintenance et mise à jour

- Vérifier régulièrement les mises à jour via `esxcli` ou le dépôt officiel
- Planifier les sauvegardes des VMs et de la configuration
- Auditer les accès et les journaux système

---

## 📌 Notes complémentaires

- Pour les environnements critiques, prévoir une redondance via cluster HA
- Pour les PME, une licence Essentials ou Essentials Plus est recommandée
