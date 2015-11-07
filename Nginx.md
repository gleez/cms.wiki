```nginx
upstream gleez {
  server unix:/var/run/php5-fpm.sock;
  # 127.0.0.1:9000
  # unix:/run/php-fpm/php-fpm.sock;
}

server {
  server_name www.example.com;
  return 301 $scheme://example.com$request_uri;
}

server {
  listen 80;

  # URL
  server_name  example.com;

  # Site public root
  root  /srv/http/example.com/public_html;
  index index.php;

  # Set the path to the logs do buffering for access log
  access_log   /var/log/nginx/gleez.local-access.log main buffer=50k;
  error_log    /var/log/nginx/gleez.local-error.log;

  # Better website experience for IE users
  add_header X-UA-Compatible "IE=Edge,chrome=1";

  # Deny showing resource into iframe
  add_header X-Frame-Options DENY;

  # Disable autodetect Conntent-Type for IE users
  add_header X-Content-Type-Options nosniff;

  # Activates the built-XSS-defense for IE users
  add_header X-XSS-Protection "1; mode=block;";

  # Disable logging for robots.txt
  location = /robots.txt  {
    access_log     off;
    log_subrequest off;
    log_not_found  off;
  }

  # Disable logging for favicon.ico
  location = /favicon.ico {
    access_log     off;
    log_subrequest off;
    log_not_found  off;
  }

  # Disable logging for sitemap.xml
  location = /sitemap.xml {
    access_log     off;
    log_subrequest off;
    log_not_found  off;
  }

  # Blocking access to all the hidden files, (.htaccess, .git, .svn etc.)
  location ~ /\. {
    return 403;
  }

  # Blocks Direct Access To these directories
  location ^~ /application/ { return 403; }
  location ^~ /modules/ { return 403; }
  location ^~ /themes/  { return 403; }
  location ^~ /system/  { return 403; }

  client_max_body_size 4M;
  client_body_buffer_size 128k;

  # Routing to gllez if required
  location / {
    # Complicate life for script kiddies
    if ( $http_user_agent ~* (nmap|nikto|wikto|sf|sqlmap|bsqlbf|w3af|acunetix|havij|appscan) ) {
          return 403;
    }

    index index.php;
    try_files $uri $uri/ @gleez;
  }

  # Cache control for static files
  location ~* ^.+\.(jpg|jpeg|gif|png|ico|css|js|swf|tiff|svg|pdf)$ {
      expires 30d;
      access_log      off;
      try_files $uri $uri/ @gleez;
  }

  # Pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
  location ~ \.php$ {
      internal;

      fastcgi_pass   gleez;

      fastcgi_index  index.php;
      fastcgi_param  DOCUMENT_ROOT    $document_root;
      fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
      fastcgi_param  QUERY_STRING     $query_string;
      # production | development | staging | testing
      fastcgi_param  GLEEZ_ENV development;

      # In some systems this file called fastcgi.conf, not fastcgi_params
      include        fastcgi_params;
  }

  # Handles the rewritten URLs to Gleez Controller
  location @gleez {
      rewrite / /index.php;
  }

}
```