# MLD
![UmmPjYE8iNHHyQND-db-plafor-notes-v3-drawio](https://github.com/user-attachments/assets/08e23c54-689b-4664-b74e-b61d10d6d5dc)
# MPD

## acquisition_level
```php
CREATE TABLE `acquisition_level` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## acquisition_status
```php
CREATE TABLE `acquisition_status` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `fk_objective` int(10) unsigned DEFAULT NULL,
  `fk_user_course` int(10) unsigned DEFAULT NULL,
  `fk_acquisition_level` int(10) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `acquisition_status_fk_objective_foreign` (`fk_objective`),
  KEY `acquisition_status_fk_user_course_foreign` (`fk_user_course`),
  KEY `acquisition_status_fk_acquisition_level_foreign` (`fk_acquisition_level`),
  CONSTRAINT `acquisition_status_fk_acquisition_level_foreign` FOREIGN KEY (`fk_acquisition_level`) REFERENCES `acquisition_level` (`id`),
  CONSTRAINT `acquisition_status_fk_objective_foreign` FOREIGN KEY (`fk_objective`) REFERENCES `objective` (`id`),
  CONSTRAINT `acquisition_status_fk_user_course_foreign` FOREIGN KEY (`fk_user_course`) REFERENCES `user_course` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## ci_sessions
```php
CREATE TABLE `ci_sessions` (
  `id` varchar(128) NOT NULL,
  `ip_address` varchar(45) NOT NULL,
  `timestamp` timestamp NOT NULL DEFAULT current_timestamp(),
  `data` blob NOT NULL,
  PRIMARY KEY (`id`),
  KEY `timestamp` (`timestamp`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## comment
```php
CREATE TABLE `comment` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `fk_trainer` int(10) unsigned DEFAULT NULL,
  `fk_acquisition_status` int(10) unsigned DEFAULT NULL,
  `comment` text DEFAULT NULL,
  `date_creation` datetime DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `comment_fk_trainer_foreign` (`fk_trainer`),
  KEY `comment_fk_acquisition_status_foreign` (`fk_acquisition_status`),
  CONSTRAINT `comment_fk_acquisition_status_foreign` FOREIGN KEY (`fk_acquisition_status`) REFERENCES `acquisition_status` (`id`),
  CONSTRAINT `comment_fk_trainer_foreign` FOREIGN KEY (`fk_trainer`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## competence_domain
```php
CREATE TABLE `competence_domain` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `fk_course_plan` int(10) unsigned DEFAULT NULL,
  `symbol` varchar(10) NOT NULL,
  `name` varchar(100) NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `competence_domain_fk_course_plan_foreign` (`fk_course_plan`),
  CONSTRAINT `competence_domain_fk_course_plan_foreign` FOREIGN KEY (`fk_course_plan`) REFERENCES `course_plan` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## course_plan
```php
CREATE TABLE `course_plan` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `formation_number` varchar(5) NOT NULL,
  `official_name` varchar(100) NOT NULL,
  `date_begin` date NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## grade
| grade | |
| -- | -- |
| PK | id |
| FK | fk_user_course |
| FK | fk_teaching_subject |
| FK | fk_teaching_module |
|    | date |
|    | is_shool |
|    | archive |
```php
CREATE TABLE `grade` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `fk_user_course` int(10) unsigned DEFAULT NULL,
  `fk_teaching_subject` int(10) unsigned DEFAULT NULL,
  `fk_teaching_module` int(10) unsigned DEFAULT NULL,
  `date` date NOT NULL,
  `grade` decimal(2,1) unsigned NOT NULL,
  `is_school` tinyint(1) NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `grade_fk_user_course_foreign` (`fk_user_course`),
  KEY `grade_fk_teaching_subject_foreign` (`fk_teaching_subject`),
  KEY `grade_fk_teaching_module_foreign` (`fk_teaching_module`),
  CONSTRAINT `grade_fk_teaching_module_foreign` FOREIGN KEY (`fk_teaching_module`) REFERENCES `teaching_module` (`id`),
  CONSTRAINT `grade_fk_teaching_subject_foreign` FOREIGN KEY (`fk_teaching_subject`) REFERENCES `teaching_subject` (`id`),
  CONSTRAINT `grade_fk_user_course_foreign` FOREIGN KEY (`fk_user_course`) REFERENCES `user_course` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## migrations
```php
CREATE TABLE `migrations` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `version` varchar(255) NOT NULL,
  `class` varchar(255) NOT NULL,
  `group` varchar(255) NOT NULL,
  `namespace` varchar(255) NOT NULL,
  `time` int(11) NOT NULL,
  `batch` int(11) unsigned NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## objective
```php
CREATE TABLE `objective` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `fk_operational_competence` int(10) unsigned DEFAULT NULL,
  `symbol` varchar(10) NOT NULL,
  `taxonomy` int(5) NOT NULL,
  `name` varchar(350) NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `objective_fk_operational_competence_foreign` (`fk_operational_competence`),
  CONSTRAINT `objective_fk_operational_competence_foreign` FOREIGN KEY (`fk_operational_competence`) REFERENCES `operational_competence` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## operational_competence
```php
CREATE TABLE `operational_competence` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `fk_competence_domain` int(10) unsigned DEFAULT NULL,
  `name` varchar(150) NOT NULL,
  `symbol` varchar(10) NOT NULL,
  `methodologic` text NOT NULL,
  `social` text NOT NULL,
  `personal` text NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `operational_competence_fk_competence_domain_foreign` (`fk_competence_domain`),
  CONSTRAINT `operational_competence_fk_competence_domain_foreign` FOREIGN KEY (`fk_competence_domain`) REFERENCES `competence_domain` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## teaching_domain

| teaching_domain              ||
| --- | ----------------------- |
| PK | id                       |
| FK | fk_teaching_domain_title |
| FK | fk_course_plan           |
|    | domain_weight            |
|    | is_eliminatory           |
|    | archive                  |


```php
CREATE TABLE `teaching_domain` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `fk_course_plan` int(10) unsigned DEFAULT NULL,
  `fk_teaching_domain_title` int(10) unsigned DEFAULT NULL,
  `domain_weight` decimal(2,1) unsigned NOT NULL,
  `is_eliminatory` tinyint(1) NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `teaching_domain_fk_course_plan_foreign` (`fk_course_plan`),
  KEY `teaching_domain_fk_teaching_domain_title_foreign` (`fk_teaching_domain_title`),
  CONSTRAINT `teaching_domain_fk_course_plan_foreign` FOREIGN KEY (`fk_course_plan`) REFERENCES `course_plan` (`id`),
  CONSTRAINT `teaching_domain_fk_teaching_domain_title_foreign` FOREIGN KEY (`fk_teaching_domain_title`) REFERENCES `teaching_domain_title` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## teaching_domain_module
| teaching_domain_module ||
| -- | ------------------ |
| PK | id                 |
| FK | fk_teaching_domain |
| FK | fk_teaching_module |
|    | archive            |


```php
CREATE TABLE `teaching_domain_module` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `fk_teaching_domain` int(10) unsigned DEFAULT NULL,
  `fk_teaching_module` int(10) unsigned DEFAULT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `teaching_domain_module_fk_teaching_domain_foreign` (`fk_teaching_domain`),
  KEY `teaching_domain_module_fk_teaching_module_foreign` (`fk_teaching_module`),
  CONSTRAINT `teaching_domain_module_fk_teaching_domain_foreign` FOREIGN KEY (`fk_teaching_domain`) REFERENCES `teaching_domain` (`id`),
  CONSTRAINT `teaching_domain_module_fk_teaching_module_foreign` FOREIGN KEY (`fk_teaching_module`) REFERENCES `teaching_module` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## teaching_domain_title

| teaching_domain_title ||
| ---| ------- |
| PK | id      |
|    | title   |
|    | archive |

```php
CREATE TABLE `teaching_domain_title` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `title` varchar(50) NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;

```

## teaching_module
| teaching_module    ||
| -- | -------------- |
| PK | id             |
|    | module_number  |
|    | name           |
|    | subject_weight |
|    | archive        |

```php
CREATE TABLE `teaching_module` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `module_number` smallint(5) unsigned NOT NULL,
  `official_name` varchar(200) NOT NULL,
  `version` int(10) unsigned NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## teaching_subject
| teaching_subject |	  |
| -- | ------------------ |
| PK | id                 |
| FK | fk_teaching_domain |
|    | name				  |
|    | subject_weight	  |
|    | archive			  |


```php
CREATE TABLE `teaching_subject` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `fk_teaching_domain` int(10) unsigned DEFAULT NULL,
  `name` varchar(50) NOT NULL,
  `subject_weight` decimal(2,1) unsigned NOT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `teaching_subject_fk_teaching_domain_foreign` (`fk_teaching_domain`),
  CONSTRAINT `teaching_subject_fk_teaching_domain_foreign` FOREIGN KEY (`fk_teaching_domain`) REFERENCES `teaching_domain` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## trainer_apprentice
```php
CREATE TABLE `trainer_apprentice` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `fk_trainer` int(11) unsigned DEFAULT NULL,
  `fk_apprentice` int(11) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `trainer_apprentice_fk_trainer_foreign` (`fk_trainer`),
  KEY `trainer_apprentice_fk_apprentice_foreign` (`fk_apprentice`),
  CONSTRAINT `trainer_apprentice_fk_apprentice_foreign` FOREIGN KEY (`fk_apprentice`) REFERENCES `user` (`id`),
  CONSTRAINT `trainer_apprentice_fk_trainer_foreign` FOREIGN KEY (`fk_trainer`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## user
```php
CREATE TABLE `user` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `fk_user_type` int(10) unsigned NOT NULL,
  `username` varchar(45) NOT NULL,
  `password` varchar(255) NOT NULL,
  `email` varchar(100) DEFAULT NULL,
  `archive` timestamp NULL DEFAULT NULL,
  `date_creation` timestamp NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`),
  KEY `user_fk_user_type_foreign` (`fk_user_type`),
  CONSTRAINT `user_fk_user_type_foreign` FOREIGN KEY (`fk_user_type`) REFERENCES `user_type` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## user_course
```php
CREATE TABLE `user_course` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `fk_user` int(10) unsigned DEFAULT NULL,
  `fk_course_plan` int(10) unsigned DEFAULT NULL,
  `fk_status` int(10) unsigned DEFAULT NULL,
  `date_begin` date NOT NULL,
  `date_end` date NOT NULL,
  PRIMARY KEY (`id`),
  KEY `user_course_fk_user_foreign` (`fk_user`),
  KEY `user_course_fk_course_plan_foreign` (`fk_course_plan`),
  KEY `user_course_fk_status_foreign` (`fk_status`),
  CONSTRAINT `user_course_fk_course_plan_foreign` FOREIGN KEY (`fk_course_plan`) REFERENCES `course_plan` (`id`),
  CONSTRAINT `user_course_fk_status_foreign` FOREIGN KEY (`fk_status`) REFERENCES `user_course_status` (`id`),
  CONSTRAINT `user_course_fk_user_foreign` FOREIGN KEY (`fk_user`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## user_course_status
```php
CREATE TABLE `user_course_status` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```

## user_type
```php
CREATE TABLE `user_type` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(45) NOT NULL,
  `access_level` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 COLLATE=utf8mb3_general_ci;
```
