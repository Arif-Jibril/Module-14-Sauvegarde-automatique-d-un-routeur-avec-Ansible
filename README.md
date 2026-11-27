# TP - Module 14 : Sauvegarde automatique d'un routeur avec Ansible
**Nom & Prénom :** Arif Jibril  
**Date :** 11 Novembre 2026  

## 1. Configuration SSH du routeur R1

Vérification de l'activation de SSH en version 2 et de la configuration des lignes VTY sur R1 :

![image](https://hackmd.io/_uploads/BJDwByzRfl.png)


---

## 2. Fichiers de configuration Ansible

### Fichier `ansible.cfg`
```ini
[defaults]
inventory = inventory/hosts.ini
host_key_checking = False
deprecation_warnings = False
```

### Fichier d'inventaire `inventory/hosts.ini`

```Ini, TOML
[cisco]
R1 ansible_host=192.168.10.1

[cisco:vars]
ansible_user=ansible
ansible_password=admin
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_become=yes
ansible_become_method=enable
ansible_become_password=admin
ansible_ssh_common_args='-o KexAlgorithms=+diffie-hellman-group14-sha1 -o HostKeyAlgorithms=+ssh-rsa -c aes128-cbc'
```

## 3. Playbook de sauvegarde

### Fichier playbooks/backup_r1.yml

```YAML
---
- name: Sauvegarde de la configuration du routeur R1
  hosts: cisco
  gather_facts: false

  vars:
    backup_dir: "{{ playbook_dir }}/../backups"

  tasks:
    - name: Créer le dossier de sauvegarde sur la VM
      ansible.builtin.file:
        path: "{{ backup_dir }}"
        state: directory
        mode: "0755"
      delegate_to: localhost
      run_once: true

    - name: Sauvegarder la running-config
      cisco.ios.ios_config:
        backup: true
        backup_options:
          filename: "{{ inventory_hostname }}_{{ lookup('pipe', 'date +%Y%m%d_%H%M%S') }}.cfg"
          dir_path: "{{ backup_dir }}"
```

## 4. Exécution du playbook de sauvegarde
![image](https://hackmd.io/_uploads/SJ5v3JGRGl.png)


## 5. Planification de la tâche avec Cron
Configuration de l'exécution automatique tous les jours à 02h00 du matin, et purge des sauvegardes de plus de 30 jours à 02h30 :

![image](https://hackmd.io/_uploads/S1HtnkMCMg.png)


## 6. Preuve de fonctionnement (Test différentiel)
Après avoir modifié la description de l'interface GigabitEthernet0/0 sur R1 avec la valeur TEST-BACKUP, une nouvelle sauvegarde a été générée. Voici la comparaison entre les deux dernières sauvegardes :

![image](https://hackmd.io/_uploads/HJS63JMRfx.png)
