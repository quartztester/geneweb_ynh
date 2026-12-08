GeneWeb est un logiciel de généalogie avec interface web, développé en France depuis 1998. Il stocke les familles dans des bases séparées, affiche les calculs d'ascendance, de descendance, de nuptialité et de consanguinité, et importe et exporte des fichiers GEDCOM.

L'application se compose de deux démons : `gwd` (parcourir les bases) et `gwsetup` (créer des bases et importer des fichiers GEDCOM). Les deux sont mandataires par nginx et protégés par les permissions YunoHost plutôt que par des comptes internes à l'application.
