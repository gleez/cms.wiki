```
server {
	listen 80;
	server_name example.com www.example.com;

	root  /srv/http/example.com/public_html;
	index index.php;

	access_log  /srv/http/example.com/logs/example.access.log;
	error_log   /srv/http/example.com/logs/example.error.log;

	client_max_body_size 4M;
	client_body_buffer_size 128k;
	#expires 24h;

	# ROUTING TO GLEEZ IF REQUIRED
	location / {
		index index.php;
		try_files $uri $uri/ @gleez;
	}

	# BLOCKS ACCESS TO . FILES (.svn, .htaccess, ...)
	location ~ /\. {
		deny  all;
	}

	# Blocks Direct Access To these directories
	location ~ /(application|modules|themes|system)/ {
		deny all;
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

	# pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
	location ~ \.php$ {
		fastcgi_index index.php;
		#fastcgi_param KOHANA_ENV production;
		# fastcgi_param   KOHANA_ENV development;

		#fastcgi_pass    unix:/run/php5-fpm.sock;
		fastcgi_pass   127.0.0.1:9000;
		include       fastcgi.conf;           
	}

	# HANDLES THE REWRITTEN URLS TO GLEEZ CONTROLLER
	location @gleez
	{
		rewrite / /index.php;
	}
}

```