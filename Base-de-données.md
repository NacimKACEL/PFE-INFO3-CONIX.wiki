drop database conix;
create database conix;
use conix;
CREATE TABLE Article
(
  `id` INT(20) UNSIGNED NOT NULL AUTO_INCREMENT,
  `link` varchar(300) NOT NULL,
  `title` varchar(300) NOT NULL,
  `description` varchar(400),
  `score` INT(10),  
  `fullText` MEDIUMTEXT,
  `ts` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;


CREATE TABLE PosWords
(
  `id` INT(20) UNSIGNED NOT NULL AUTO_INCREMENT,
  `posWord` varchar(70),
  `article_id` INT(20) UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`article_id`) REFERENCES Article(`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

CREATE TABLE NegWords
(
  `id` INT(20) UNSIGNED NOT NULL AUTO_INCREMENT,
  `negWord` varchar(70),
  `article_id` INT(20) UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`article_id`) REFERENCES Article(`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;


delete from PosWords where 1;
delete from NegWords where 1;
delete from Article where 1;