### Contrôle d'accès

GeneWeb n'a pas de système d'utilisateurs intégré dans ce paquet : aucun des deux démons ne demande de connexion. Qui accède à quoi est décidé par les permissions YunoHost :

- `geneweb` (URL principale) : parcourir les bases. Par défaut `visitors` = entièrement public. Modifiez-le dans la webadmin (Applications → geneweb → Permissions) si les données ne doivent pas être publiques.
- `geneweb.gwsetup` (`<path>/gwsetup`) : créer des bases, importer et exporter des GEDCOM, modifier les paramètres d'une base. Restreint aux `admins`.

### Importer un fichier GEDCOM

1. Connectez-vous au portail YunoHost en tant qu'admin.
2. Ouvrez `https://votre.domaine/geneweb/gwsetup/`.
3. Créez une base (ou choisissez-en une existante) et utilisez « Import from GEDCOM » / le formulaire `ged2gwb`.
4. Si la nouvelle base n'apparaît pas dans l'interface de navigation, redémarrez le service : `sudo systemctl restart geneweb`.

### Emplacement des données

Les bases se trouvent dans `/home/yunohost.app/<app>/bases` (répertoires `<name>.gwb` et fichiers de configuration `<name>.gwf`). Elles sont incluses dans les sauvegardes d'applications YunoHost. Les journaux sont dans `/var/log/<app>/`.
