```nginx
server {
  listen 80;

  # For example URL: www.gleez.local
  server_name  example.com www.example.com;

  # Site public root
  root         /srv/http/example.com/public_html;
  index        index.php;

  # Set the path to the logs do buffering for access log
  access_log   /srv/http/example.com/logs/example.access.log main buffer=50k;
  error_log    /srv/http/example.com/logs/example.error.log;

  # Better website experience for IE users
  add_header X-UA-Compatible "IE=Edge,chrome=1";

  # Disable logging for robots.txt
  location = /robots.txt  {
    access_log off;
    log_subrequest off;
    log_not_found off;
  }

  # Disable logging for favicon.ico
  location = /favicon.ico {
    access_log off;
    log_subrequest off;
    log_not_found off;
  }

  # Disable logging for sitemap.xml
  location = /sitemap.xml {
    access_log off;
    log_subrequest off;
    log_not_found off;
  }

  # Blocking access to all the hidden files, (.htaccess, .git, .svn etc.)
  location ~ /\. {
    deny  all;
  }

  # Blocks Direct Access To these directories
  location ^~ /application/ { return 403; }
  location ^~ /modules/ { return 403; }
  location ^~ /themes/ { return 403; }
  location ^~ /system/ { return 403; }

  client_max_body_size 4M;
  client_body_buffer_size 128k;
  #expires 24h;

  # ROUTING TO GLEEZ IF REQUIRED
  location / {
      index index.php;
      try_files $uri $uri/ @gleez;
  }


  # www. redirect
  if ($host ~* ^(www\.)(.+)) {
      set $rawdomain $2;
      rewrite ^/(.*)$  http://$rawdomain/$1 permanent;
  }

  # CACHE CONTROL FOR STATIC FILES
  location ~* ^.+\.(jpg|jpeg|gif|png|ico|css|js|swf|tiff|svg|pdf)$ {
      expires 30d;
      access_log      off;
      #try_files $uri =404;
      try_files $uri $uri/ @gleez;
  }

  # Pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
  location ~ \.php$ {
      internal;

      # 127.0.0.1:9000 | unix:/run/php5-fpm.sock;
      fastcgi_pass     127.0.0.1:9000;

      fastcgi_index  index.php;
      fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
      fastcgi_param  QUERY_STRING     $query_string;
      # production | development | staging | testing
      #fastcgi_param  GLEEZ_ENV production;

      include          fastcgi.conf;
  }

  # HANDLES THE REWRITTEN URLS TO GLEEZ CONTROLLER
  location @gleez {
      rewrite / /index.php;
  }

}

```