## article
  name|prop|description
  -|-|-
  `id` |int(11) NOT NULL AUTO_INCREMENT|
  `title` |varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
  `text` |text COLLATE utf8_unicode_ci,
  `html` |text COLLATE utf8_unicode_ci,
  `author_id`| int(11) DEFAULT NULL,
  `author_name`| varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
  `type` |varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
  `tag` |varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
  `status` |int(11) DEFAULT NULL,
  `created_at` |timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `updated_at` |timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',
  `url` |varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
## tag
  name|prop|description
  -|-|-
  `id` |int(11) NOT NULL AUTO_INCREMENT,
  `name` |text COLLATE utf8_unicode_ci,
  `url`| text COLLATE utf8_unicode_ci,
  `status`| int(11) DEFAULT '0',
  `description`| text COLLATE utf8_unicode_ci,
  `type`| int(11) DEFAULT '0',



## 关系表