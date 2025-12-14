# Deploiement-mediawiki-avec-Ansible

>**Ansible** est un outil d'automatisation informatique écrit en Python. Il peut **configurer** des systèmes, **déployer** des logiciels et **orchestrer des tâches** informatiques avancées, telles que des déploiements continus.

j'ai grâce à ansible et ses outils, configuré un serveur web Apache pour accueillir le site mediawiki et une base de donnée MariaDb. Ces configurations ont été faite depuis un node manager qui contrôle les nodes; il dispose d'une version Ansible d'installé pour leur pousser les tâches d'automatisation grâce aux commandes `ansible` et `ansible-playbook`

------------------------------------------------------------------------------------------

### Préréquis

 - 3 machines ou VM (Node manager et les deux nodes serveur web et base de donnée ) système Linux
 - Python d'installé et virtualenv (qui sera utilisé pour installer Ansible grâce à `pip`) sur le node manager : ` sudo apt-get install python3-virtualenv`
 - Ssh d'installé sur les machines : ` sudo apt-get install openssh-server`
 - Ansible d'installé
------------------------------------------------------------------------------------------

### Installation d'ansible sur le node manager

Pour cela ajouter un utilsateur pour une meilleure organisation :
` sudo adduser user-ansible `
Puis connecté vous à l'utilisateur : ` su - user-ansible`
Maintenant que cela est fait il faut créer l'environnement de travail virtuel, grâce à virtualenv : ` virtualenv ansible` , puis il faut l'activer :
` source ansible/bin/activate`
Maintenant que nous sommes dans l'environnement, nous allons installer **Ansible** avec pip :
	`pip install ansible`

On peut vérifier en faisant `ansible --version` ou encore avec la commande qui permet de découvrir les outils ansible installé:
		`ls ansible/bin/ansible* -l`

------------------------------------------------------------------------------------------

### Définir un inventaire des nodes

On va configurer la résolution de nomv ia le fichier /etc/hosts sur les nodes sous la forme suivante :
		`@ip nom`
		exemple : 192.168.122.11 http1

> Pour fonctionner, Ansible a besoin d’un **fichier inventaire**. Ce fichier contient la liste des nodes. C'est le fichier inventaire.ini vous pouvez le modifier selon votre bon vouloir.

------------------------------------------------------------------------------------------

### Vérifier l'intéraction entre le node manager et les nodes : **connexion SSH** entre le node manager et les nodes ; **ping** avec Ansible sur les nodes

- **connexion SSH** entre le node manager et les nodes :
    ` ssh root@http1`
	  ` ssh root@bdd1`
- **ping** avec Ansible sur les nodes :
    `ansible -i inventaire.ini -m ping http1 --user root --ask-pass`
      - *-i : indique à Ansible l’emplacement du fichier inventaire
      - -m : indique à Ansible d’utiliser le module ping ;
      - http1 : indique à Ansible de faire l’action sur le node **http1** ;
      - --user : indique à Ansible d’utiliser l’utilisateur root pour se connecter au node (pas le choix pour le moment, car c’est le seul compte dont vous disposez)
      - --ask-pass : indique à Ansible de demander le **mot de passe SSH** 
      - http1 : indique à Ansible de lancer la commande sur le node http1*.
  
  Exemple de sortie attendue :
  ```
  http1 | SUCCESS => {
	    "ansible_facts": {
	        "discovered_interpreter_python": "/usr/bin/python3.13"
	    },
	    "changed": false,
	    "ping": "pong"
	}
  ```
Ansible ne lance pas la commande ping, il lance un module qui fait la même chose que la commande ping.

------------------------------------------------------------------------------------------

### Communication avec les nodes (à faire de puis le node manager)

#### Vérification que python est installé sur les nodes - utilisation du module raw 

  `ansible -i inventaire.ini -m raw -a "apt install -y python3" http1 --user root --ask-pass`
  Exemple de sortie attendue :
  ```
  http1 | CHANGED | rc=0 >>
  python3 is already the newest version (3.13.5-1).
  python3 set to manually installed.
  Summary:
	  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 0
	Shared connection to bdd1 closed.
  ```

#### Création d'un utilisateur sur les nodes

  Avant de créer, j'ai générer un mot de passe chiffré avec ansible, avant ça il faut installer passlib depui votre environnement de travail virtuel : ` pip install passlib`, puis on peut donc lancer la commande :
    `ansible localhost -i inventaire.ini -m debug -a "msg ={{'passforce'|password_hash('sha512','secretsalt')}}" `
        - *localhost : permet d'indique à ansible de lancer la commande en local sur le node manager*
        - *debug avec l'argument msg : transforme le mot de passe *passforce* en une **chaîne chiffrée** avec l’algorithme **sha512***
        - * "secretsalt" est ce qu’on appelle le *sel*. C’est un mot qui permet de renforcer la sécurité de l’algorithme en apportant une inconnue en plus dans le processus de cryptage du mot de passe*
         
  Exemple de sortie attendue :
      ```
      localhost | SUCCESS => {
          "msg": "$6$rounds=656000$secretsalt$n5LY9Y4Ef8Fw4DZNJ0IVBetYyus0hsxF4qUXdjL1YtdJxVXdPJ6Tz.LaHX/gFCWXONt9YASTDX5I5PMYyAbtK1"
      	}
      ```

  Création de l'utilisateur proporement dite :
        `ansible -i inventaire.ini -m user -a 'name=user-ansible password=$6$rounds=656000$secretsalt$n5LY9Y4Ef8Fw4DZNJ0IVBetYyus0hsxF4qUXdjL1YtdJxVXdPJ6Tz.LaHX/gFCWXONt9YASTDX5I5PMYyAbtK1' --user root --ask-pass all`
        
  Exemple de sortie attendue :
  ```
         bdd1 | CHANGED => {
          "ansible_facts": {
              "discovered_interpreter_python": "/usr/bin/python3.13"
          },
          "changed": true,
          "comment": "",
          "create_home": true,
          "group": 1000,
          "home": "/home/user-ansible",
          "name": "user-ansible",
          "password": "NOT_LOGGING_PASSWORD",
          "shell": "/bin/sh",
          "state": "present",
          "system": false,
          "uid": 1000
          }
          http1 | CHANGED => {
              "ansible_facts": {
                  "discovered_interpreter_python": "/usr/bin/python3.13"
              },
              "changed": true,
              "comment": "",
              "create_home": true,
              "group": 1000,
              "home": "/home/user-ansible",
              "name": "user-ansible",
              "password": "NOT_LOGGING_PASSWORD",
              "shell": "/bin/sh",
              "state": "present",
              "system": false,
              "uid": 1000
          }
  ```

#### Attribution des droits sudo au nouvel utilisateur
  `ansible -i inventaire.ini -m user -a 'name=user-ansible groups=sudo append=yes ' --user root --ask-pass all`
  Exemple de sortie attendue :
  ```
      http1 | CHANGED => {
	    "ansible_facts": {
	        "discovered_interpreter_python": "/usr/bin/python3.13"
	    },
	    "append": true,
	    "changed": true,
	    "comment": "",
	    "group": 1000,
	    "groups": "sudo",
	    "home": "/home/user-ansible",
	    "move_home": false,
	    "name": "user-ansible",
	    "shell": "/bin/sh",
	    "state": "present",
	    "uid": 1000
    	}
    	
    	bdd1 | CHANGED => {
    	    "ansible_facts": {
    	        "discovered_interpreter_python": "/usr/bin/python3.13"
    	    },
    	    "append": true,
    	    "changed": true,
    	    "comment": "",
    	    "group": 1000,
    	    "groups": "sudo",
    	    "home": "/home/user-ansible",
    	    "move_home": false,
    	    "name": "user-ansible",
    	    "shell": "/bin/sh",
    	    "state": "present",
    	    "uid": 1000
    	}    
  ```

#### Création d'une paire de clés SSH

 Pour le faire, j'ai utilisé ecdsa : `ssh-keygen -t ecdsa` , à la suite j'ai laisser tout par défaut.
 Puis j'ai utiliser le module authorized_key pour enregister la clé publique de l'utilisateur user-ansible sur tous les nodes, pour pouvoir ainsi se connecter à celui-ci en ssh sans mot de passe :
 `ansible -i inventaire.ini -m authorized_key -a 'user=user-ansible state=present key="{{ lookup("file", "/home/user-ansible/.ssh/id_ecdsa.pub") }}"' --user user-ansible --ask-pass --become --ask-become-pass all`

Exemple de sortie attendue :
  ```
  http1 | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.13"
    },
    "changed": true,
    "comment": null,
    "exclusive": false,
    "follow": false,
    "key": "ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBJfnOMerROOBC8R/F7Jns/ucNwT73H3dcXhVBA4uDP7UGz6Wv7n+OUh9mZQKzzcit+DUfI+en1FPgWXd9Hv4ah0= user-ansible@96c88683696e",
    "key_options": null,
    "keyfile": "/home/user-ansible/.ssh/authorized_keys",
    "manage_dir": true,
    "path": null,
    "state": "present",
    "user": "user-ansible",
    "validate_certs": true
    }
    
  bdd1 | CHANGED => {
        "ansible_facts": {
            "discovered_interpreter_python": "/usr/bin/python3.13"
        },
        "changed": true,
        "comment": null,
        "exclusive": false,
        "follow": false,
        "key": "ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBJfnOMerROOBC8R/F7Jns/ucNwT73H3dcXhVBA4uDP7UGz6Wv7n+OUh9mZQKzzcit+DUfI+en1FPgWXd9Hv4ah0= user-ansible@96c88683696e",
        "key_options": null,
        "keyfile": "/home/user-ansible/.ssh/authorized_keys",
        "manage_dir": true,
        "path": null,
        "state": "present",
        "user": "user-ansible",
        "validate_certs": true
    }
```

---------------------------------------------------------------------------------------

### Organiser les opérations de déploiement 

Vous pouvez retouvez sur le repo les *rôles*.

Pour chiffrer les mots de passe comme ce qui a été fait pour 'mediawiki_db_password' ou 'mediawiki_admin_password dans le fichier main.yml dans  /mediawiki/commun/defaults présentant des variables globales; on utilise **ansible-vault** :
  `ansible-vault encrypt_string 'MediawikiAdm!n2024' --name 'mediawiki_db_password'`
  Exemple de sortie attendue :
  ```
  mediawiki_db_password: !vault | $ANSIBLE_VAULT;1.1;AES256 636433316133373136356261616432646431373734623437346133366262663165626632353130346561316139383138313732653066373461336235316362340a373236616432666538363139366532373832376661316631616537653962373139326364316630303961666636323037393736393336633339396538363739650a6561373737616637613731636435333266643337353062636336336239643239
  ```

---------------------------------------------------------------------------------------

### Assemblez les opérations avec les playbooks pour automatiser le déploiement

> Un **playbook** est un **fichier de configuration YAML** contenant une suite de jeux d’instructions, ou _plays_ en anglais. Chacun peut être constitué d’options, et fait appel à **un ou plusieurs rôles**. Il permet de décrire une **stratégie de déploiement**, ou de configuration, en **structurant** les actions nécessaires.

J'ai créer 03 playbooks :
  Un pour **installer Apache**.
  Un pour **installer MariaDB**.
  Un pour **configurer MediaWiki**. 

L’ordre d'exécution de ces playbooks est important, car les rôles de configuration dépendent des rôles d’installation. Les serveurs **Apache** et **MariaDB** doivent être **installés** **avant** que la **configuration** de MediaWiki puisse être lancée. De la même façon, la **configuration** de MediaWiki sur le serveur **MariaDB** doit être effectuée **avant** la configuration du serveur state: present.

----------------------------------------------------------------------------------------

### Lancer les playbook

Voici les commandes  :
```
  ansible-playbook -i inventaire.ini --user user-ansible --become --ask-become-pass install-apache.yml
  ansible-playbook -i inventaire.ini --user user-ansible --become --ask-become-pass install-mariadb.yml
  ansible-playbook -i inventaire.ini --user user-ansible --become --ask-become-pass install-mediawiki.yml
```

Exemple de sortie attendue :

```
  (ansible) user-ansible@node-manager:~$ ansible-playbook -i inventaire.ini --user user-ansible --become --ask-become-pass install-apache.yml BECOME password: PLAY [Installation apache] *************************************************************************************** TASK [Gathering Facts] ******************************************************************************************* ok: [http1] TASK [apache : apache installation] ****************************************************************************** changed: [http1] TASK [apache : apache service activation] ************************************************************************ ok: [http1] TASK [apache : install php packages] ***************************************************************************** changed: [http1] RUNNING HANDLER [apache : apache restart] ************************************************************************ changed: [http1] PLAY RECAP ******************************************************************************************************* 
  http1 : ok=5 changed=3 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```
---------------------------------------------------------------------------------------
### Vériification finale

Rendez vous sur votre VM avec le serveur web et lancez votre navigateur et rendez vous sur `http://http1/mediawiki`

Vous pouvez créer votre compte et vous connectez pour vérifier que la base de donnée est bien configurée. Vous pouvez allez plus loin dans la vérification en consultant la base de donnée depuis votre VM qui la contient, pour accéder vous taper la commande suivante dans le terminal :
  `mysql -u root -p` 
Vous mettez le mot de passe, puis vous choisissez la base donnée : ` USE mediawiki ;` , après vous faire des oéprations CRUD.

Un exemple serait de consulter la table _user_ : `SELECT * FROM user;`

---------------------------------------------------------------------------------------
### Fin




  

