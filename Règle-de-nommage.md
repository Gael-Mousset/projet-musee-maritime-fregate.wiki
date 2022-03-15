L'intégralité des nommages seront en `Anglais`

## Nommage des commits :

Les messages de commit devront respecter la forme suivante :

`<type>(<portée>) : <sujet>`

`<type>` devra prendre uniquement l'une des valeurs suivantes : 

- ci : changements concernant les fichiers et scripts d’intégration ou de configuration (Travis, Ansible, BrowserStack…)
- feat : ajout d’une nouvelle fonctionnalité
- fix : correction d’un bug
- refactor : modification qui n’apporte ni nouvelle fonctionalité ni d’amélioration de performances
- style : changement qui n’apporte aucune alteration fonctionnelle ou sémantique (indentation, mise en forme, ajout d’espace, renommante d’une variable…)
- docs : rédaction ou mise à jour de documentation
- test : ajout ou modification de tests

`<portée>` représente la fonctionnalité impactée

`<sujet>` décrit les modifications apportées en utilisant la syntaxe suivante :
- add/update/delete/... register form (#numIssue<issue> si nécessaire)

Exemple de commit : `feat(US1) : add register form #1`

## Nommage des merge request :
