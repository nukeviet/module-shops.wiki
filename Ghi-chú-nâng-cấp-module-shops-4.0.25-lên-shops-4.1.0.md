Chạy lần lượt các đoạn SQL sau:
```
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'shops', 'sortdefault', '0');

ALTER TABLE `nv4_shops_rows` ADD `vi_tag_title` VARCHAR(255) NOT NULL DEFAULT '' AFTER `vi_address`, ADD `vi_tag_description` MEDIUMTEXT NOT NULL AFTER `vi_tag_title`;

ALTER TABLE `nv4_shops_catalogs` ADD `vi_tag_description` MEDIUMTEXT NOT NULL AFTER `vi_keywords`;
```