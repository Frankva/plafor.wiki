# Suppressions
Ce document est obselète, il a été remplacer par [Gestion-des-contraintes-en-cas-de-suppresion](../Gestion-des-contraintes-en-cas-de-suppresion)
<details>
<summary>Schéma de la base de données</summary>

![db_plafor_notes_v3 drawio](https://github.com/user-attachments/assets/fb5efeed-cb24-4f94-9cfd-8dce24fc34de)

</details>

## Réflexion
### Notes [`grade`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#grade)
La suppression d'une note efface une note. Il n'y a pas de conséquences sur
les autres tables.
### Sujets [`teaching_subject`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_subject)
La suppression d'un sujet entraînerait des notes sans sujet ni module. Pour
éviter cela, il est possible de :
- Effacer les notes liées au sujet avant de le supprimer.

Ou bien :
- Interdire la suppression des sujets et autoriser seulement la désactivation.
### Modules [`teaching_module`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_module)
La suppression d'un module entraînerait des notes sans sujet ni module, ainsi
que des liens dans la table intermédiaire avec des valeurs null. Pour éviter
cela, il est possible de :
- Effacer les liens dans la table intermédiaire en même temps que le module.
- Effacer les notes liées au module avant de le supprimer.

Ou bien :
- Interdire la suppression des modules et autoriser seulement la désactivation.
### Modules_par_domaine [`teaching_domain_module`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_domain_module)
La suppression du lien entre un module et un domaine ne cause pas de problèmes.
Cependant, il est possible de vérifier si un module n'est relié à rien pour
l'effacer.
### Domaines [`teaching_domain`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_domain)
La suppression d'un domaine entraînerait des sujets et des modules sans
domaine, ainsi que des titres non utilisés. Pour éviter cela, il est possible
de :
- Vérifier si un titre n'est relié à rien pour l'effacer.
- Vérifier si un sujet n'est relié à rien pour l'effacer (voir
  [Sujets](#sujets-teaching_subject)).
- Vérifier si un module n'est relié à rien pour l'effacer (voir
  [Modules_par_domaine](#modules_par_domaine-teaching_domain_module) et
  [Modules](#modules-teaching_module)).

Ou bien :
- Interdire la suppression des domaines et autoriser seulement la désactivation.
### Titres_de_domaine [`teaching_domain_title`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_domain_title)
La suppression d'un titre ne cause pas de problèmes (dans la base de données,
bogue possible dans l’application), mais il y aurait des domaines sans titre.

## Proposition
- Permettre la suppression des notes.
- Interdire la suppression des sujets et autoriser seulement la désactivation.
- Interdire la suppression des modules et autoriser seulement la désactivation.
- Permettre la suppression du lien entre les domaines et les modules.
- Interdire la suppression des domaines et autoriser seulement la
  désactivation.
- Interdire la suppression des titres et autoriser seulement la désactivation.
