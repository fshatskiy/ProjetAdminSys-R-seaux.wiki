# Configuration fail2ban

### Pré réquis 
1. Mise à jour - `apt-get update`
2. VIM

## Installation et configuration du fail2ban
### Installation
fail2ban - `apt-get install fail2ban`

### Configuration
On doit donc éditer le fichier `etc/fail2ban/jail.conf`, avec VIM :

`vim /etc/fail2ban/jail.conf`

1. Chercher la ligne qui commence par « **ignoreip** » > 
Cette ligne définit les adresses IP qui seront ignorées par le processus de filtrage de fail2ban.
Cela peut être pratique pour ne pas s'auto-ban du serveur. 
***

2. Ajoutez votre IP derrière l’IP locale (en laissant un espace entre l’IP 127.0.0.1/8 et la votre).
***

3. Puis, on va chercher la ligne qui commence par « bantime ». **C’est elle qui définit la durée du bannissement**. 
(600 sec = 10 minutes, 86400 sec = 1 jour, 604800 sec = 1 semaine)
Si un utilisateur essaie de se connecter en SSH et qu’il échoue un trop grand nombre de fois, il sera « emprisonné » pendant 10 minutes.
***

4. Cherchez ensuite les lignes qui commencent par « **findtime** » et « « **maxretry** ». Findtime, c’est le laps de temps au cours duquel on a le droit de se tromper à plusieurs reprises, et « **Maxretry** », c’est le nombre d’essais autorisés au cours de ce laps de temps.
***

5. On va également regarder ce qu’il y a sur la ligne qui commence par «** mta **».
Par défaut, on a mta = sendmail. Ca veut simplement dire que fail2ban utilisera le logiciel « sendmail » pour vous notifier des Ban
***

6. Pour ça, on recherche la ligne « **destemail** », et on ajoute l’adresse de destination du dit-mail
`Destemail = f.shatskiy@students.ephec.be`
***

7. Redémarrer fail2ban

### Installation de sendmail

1. `Apt-get install sendmail`
2. On valide avec « Y », et on vérifie que tout se passe bien en s’envoyant un mail de test grâce à la commande suivante :

`echo "Subject: test" | /usr/lib/sendmail -v f.shatskiy@students.ephec.be`
