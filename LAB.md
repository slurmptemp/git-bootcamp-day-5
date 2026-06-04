# LAB — день 5

## Базовая задача — `01-history-detective`

### Часть 1 — pickaxe и blame

**Коммит с паролем БД (`wp_s3cr3t`):**

- Хеш: `ddaed7a`
- Что изменилось (1–2 предложения):
    - В файл **vars/main.yml** добавили пароль к БД в открытом виде.

```bash

# git log -S 'wp_s3cr3t' --oneline
ddaed7a feat(wordpress): add WordPress download and configuration
# git show ddaed7a
commit ddaed7aff3e433beaa648b8544a0d9f7a15e287e
Author: Git Bootcamp Starter <bootcamp@example.com>
Date:   Thu May 28 08:49:38 2026 +0200

    feat(wordpress): add WordPress download and configuration

diff --git a/site.yml b/site.yml
index 00b0508..dc269d6 100644
--- a/site.yml
+++ b/site.yml
@@ -40,3 +40,14 @@
    src: php-fpm.conf.j2
    dest: "/etc/php/{{ php_version }}/fpm/pool.d/wordpress.conf"
    notify: Restart php-fpm
+
+  - name: Download WordPress
+    ansible.builtin.get_url:
+      url: "{{ wordpress_download_url }}"
+      dest: /tmp/wordpress.tar.gz
+
+  - name: Deploy wp-config.php
+    ansible.builtin.template:
+      src: wp-config.php.j2
+      dest: /var/www/wordpress/wp-config.php
+      mode: "0640"
diff --git a/templates/wp-config.php.j2 b/templates/wp-config.php.j2
index e69de29..2f955a2 100644
--- a/templates/wp-config.php.j2
+++ b/templates/wp-config.php.j2
@@ -0,0 +1,5 @@
+<?php
+define('DB_NAME', '{{ wp_db_name }}');
+define('DB_USER', '{{ wp_db_user }}');
+define('DB_PASSWORD', '{{ db_password }}');
+define('DB_HOST', 'localhost');
diff --git a/vars/main.yml b/vars/main.yml
index 9d8fcb3..96e92b8 100644
--- a/vars/main.yml
+++ b/vars/main.yml
@@ -6,3 +6,5 @@ wp_db_user: wp_user
php_version: "8.2"
nginx_client_max_body_size: "10m"
nginx_keepalive_timeout: 30
+db_password: "wp_s3cr3t"
+wordpress_download_url: "https://wordpress.org/latest.tar.gz"
```

**Строка `client_max_body_size` (blame):**

- Автор из `git blame`: `Git Bootcamp Starter`
- Хеш коммита: `c93c5315`
- Кратко, что сделал этот коммит: `захардкодил значения client_max_body_size`

```bash
# git blame -L '/client_max_body_size/,+3' templates/nginx.conf.j2
c93c5315 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 5)     client_max_body_size 64m;
c93c5315 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 6)     keepalive_timeout 65;
3324c769 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 7) 
➜  wordpress-deploy git:(main) ✗ 
```

### Часть 2 — reset --hard и reflog

- Хеш HEAD **до** `reset --hard HEAD~2`: `8bf4ed7`
- Хеш из `reflog`, на который откатывались при восстановлении: `ddaed7a`
- Полная команда восстановления: `git reset --hard HEAD~2`

```bash
# git reflog | head -10
8bf4ed7 HEAD@{0}: clone: from /home/dev1/Documents/Slurm/Git/Day05/../git-bootcamp/hometasks/day5/starter/wordpress-deploy.bundle
```

### Часть 3 — revert

- Хеш отменённого коммита (`fix(nginx): update nginx template defaults and keepalive_timeout`): `c93c531`
- Заголовок revert-коммита (как в `git log --oneline -1` после revert): `"fix(nginx): update nginx template defaults and keepalive_timeout"`
- Хеш security-коммита после ротации пароля: `d874450`
- Первая строка body этого security-коммита: `Database password has been rotated.`
- Как теперь выглядит строка в `vars/main.yml` вместо открытого пароля: `# db_password: ""`

**Revert vs reset --hard:**

`revert` уместен для работы в команде на публичной ветке, при необходимости, явно зафиксировать ( дополнительным коммитом ) отмену определённого коммита, например, багфикс.

`reset --hard` уместен на приватной ветке, если нужно почистить историю, убрать лишние коммиты, однако хэши коммитов измянтся и если через `push` такую ветки отправить в `remote`, тот кто- ранее слил эту ветку ранее, локально будет хранить другую историю и хэши.

---
