### Changes to the database that you need to spend if your version...

#### 0.9.9.2 or older

```sql
ALTER TABLE `modules` CHANGE `version` `version` DECIMAL(10, 2) NOT NULL DEFAULT '0.00';
ALTER TABLE `sessions` CHANGE `contents` `contents` LONGTEXT CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL;
ALTER TABLE `users` ADD `homepage` VARCHAR(255) NULL AFTER `dob`;
ALTER TABLE `widgets` ADD `icon` varchar(255) DEFAULT 'icon-none';
```

#### 0.9.11 or older

```sql
ALTER TABLE `users` ADD `bio` varchar(800) COLLATE 'utf8_general_ci' NULL AFTER `homepage`;
```

#### 0.9.17 or older
```sql
DELETE FROM `modules` WHERE `name` = 'gleez';
```

#### 0.9.18 or older
```sql
ALTER TABLE `posts` ADD `image` VARCHAR( 255 ) DEFAULT NULL AFTER `layout`;
ALTER TABLE `posts_versions` ADD `image` VARCHAR( 255 ) DEFAULT NULL AFTER `layout`;
```

#### 0.9.19 or older
```sql
INSERT INTO `widgets` (`name`, `title`, `module`, `theme`, `status`, `region`, `weight`, `cache`, `visibility`, `pages`, `roles`, `show_title`, `body`, `format`, `icon`)
VALUES
('blog/announce', 'Announce of Recent Blogs', 'gleez', NULL, 0, '-1', 0, 0, 0, NULL, NULL, 1, NULL, 1, 'icon-none');
```

#### 0.9.21 or older
```sql
INSERT INTO `widgets` (`name`, `title`, `module`, `theme`, `status`, `region`, `weight`, `cache`, `visibility`, `pages`, `roles`, `show_title`, `body`, `format`, `icon`)
VALUES
('blog/announce', 'Announce of Recent Blogs', 'gleez', NULL, 0, '-1', 0, 0, 0, NULL, NULL, 1, NULL, 1, 'icon-none');
```

#### 0.9.25 or older
```sql
ALTER TABLE `users` CHANGE `timezone` `timezone` varchar(32) DEFAULT 'UTC';
ALTER TABLE `users` CHANGE `language` `language` varchar(12) DEFAULT 'en_US';
```