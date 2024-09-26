# Gestion des contraintes en cas de suppresion

## grade
L'archivage (soft delete) ou la suppression (hard delete) d'une note sont toujours possibles.
- Il n'y a pas de conséquences sur les autres tables.

## teaching_subject
L'archivage (soft delete) d'une matière est toujours possible.
- Les notes qui sont liées à une matière archivée doivent toujours être prises en compte dans les bulletins de notes des apprentis.

La suppression (hard delete) d'une matière ne doit être possible que si aucune note ne lui est liée. Dans le cas contraire, la suppression doit être empêchée.

## teaching_module
L'archivage (soft delete) d'un module est toujours possible.
- Les notes qui sont liées à un module archivé doivent toujours être prises en compte dans les bulletins de notes des apprentis.
- Les modules archivés doivent toujours apparaître dans la liste de modules des teaching_domain auquel il sont liés.

La suppression (hard delete) d'un module ne doit être possible que si aucune note et aucun teaching_domain ne lui sont liés. Dans le cas contraire, la suppression doit être empêchée.

## teaching_domain_module
Il n'y a pas d'intérêt à garder une archive (soft delete) d'une liaison entre un module et un domaine d'enseignement. L'archivage de ces liaisons n'a dont pas à être proposé.

La suppression (hard delete) d'une liaison entre un module et un domaine d'enseignement est toujours possible.
- Il n'y a pas de conséquences sur les autres tables.

## teaching_domain
L'archivage (soft delete) d'un domaine d'enseignement est toujours possible.
- Les matières (teaching_subject) liées à ce domaine d'enseignement doivent être archivées en même temps.
- Les liaisons de ce domaine d'enseignement avec des modules (teaching_domain_modules) doivent être archivées en même temps.

La suppression (hard delete) d'un domaine d'enseignement ne doit être possible que s'il n'a aucune liaison avec des modules et s'il n'est lié à aucune matière (teaching_subject). Dans le cas contraire, la suppression doit être empêchée.

## teaching_domain_title
L'archivage (soft delete) d'un titre de domaine d'enseignement est toujours possible.
- Les domaines d'enseignements qui sont liés à ce titre doivent continuer à l'afficher. 
- Les nouveaux domaines d'enseignement qui seront créés ne doivent pas pouvoir sélectionner un titre qui a été archivé.

La suppression (hard delete) d'un titre de domaine d'enseignement ne doit être possible que s'il n'a aucun domaine d'enseignement qui lui est lié. Dans le cas contraire, la suppression doit être empêchée.

