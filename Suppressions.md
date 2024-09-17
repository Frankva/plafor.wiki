# Suppressions

![UmmPjYE8iNHHyQND-db-plafor-notes-v3-drawio](https://github.com/user-attachments/assets/08e23c54-689b-4664-b74e-b61d10d6d5dc)

## Notes [`grade`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#grade)
la suppression d'une note efface une note. Il n'y a pas de conséquences sur
les autres tables.
## Sujets [`teaching_subject`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_subject)
la suppression d'un sujet entraînerait des notes sans sujet ni module. Pour
éviter cela, il est possible de :
- Effacer les notes liées au sujet avant de le supprimer.
- Ou bien juste désactivé.
## Modules [`teaching_module`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_module)
la suppression d'un module entraînerait des notes sans sujet ni module, ainsi
que des liens dans la table intermédiaire avec des valeurs null. Pour éviter
cela, il est possible de :
- Effacer les liens dans la table intermédiaire en même temps que le module.
- Effacer les notes liées au module avant de le supprimer.
## Modules_par_domaine [`teaching_domain_module`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_domain_module) :
la suppression d'un module d'un domaine ne cause pas de problèmes. Cependant,
il est possible de vérifier si un module n'est relié à rien pour l'effacer.
## Domaines [`teaching_domain`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_domain)
la suppression d'un domaine entraînerait des sujets et des modules sans
domaine, ainsi que des titres non utilisés. Pour éviter cela, il est possible
de :
-   Vérifier si un titre n'est relié à rien pour l'effacer.
-   Vérifier si un sujet n'est relié à rien pour l'effacer (voir
	[Sujets](#sujets-teaching_subject)).
-   Vérifier si un module n'est relié à rien pour l'effacer (voir
	[Modules_par_domaine](#modules_par_domaine-teaching_domain_module) et
	[Modules](#modules-teaching_module)).
## Titres_de_domaine [`teaching_domain_title`](https://github.com/Frankva/plafor/wiki/Sch%C3%A9ma-de-la-base-de-donn%C3%A9es#teaching_domain_title)
la suppression d'un titre ne cause pas de problèmes, mais il y aurait des
domaines sans titre.
