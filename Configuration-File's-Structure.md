Our configuration system is inspired by nginx, but intentionnaly simplified for the webserv project.

The configuration file is structured using hierarchical clocks. The top-level context only allows ```server``` blocks.

Each ```server``` block may contain multiple ```location`` blocks.

```
main
 └── server
      └── location
```

## Directives types

The configuration file supports two types of directives

### Simple directives

A simple directive:
* Contains a name followed by one or more parameters
* Ends with semicolon ```;```

Example:

```
listen 8080;
root /var/www/html;
client_max_body_size 10;
```

### Block directives

A block directive:
* Has a name and optional parameter
* Is followed by ```{``` and close with ```}```
* Contains nested directives

Example:

```
server {
	listen 8080;
	server_name localhost;

	location / {
		allowed_methods GET POST;
		autoindex off;
	}
}
```

## Context Rules

### Main context

Only ```server``` blocks are allowed in the main context.

Any other directives at the top level results in a configuration error.

### Server context

The ```server``` block define a virtual server.

Allowed directives inside ```server``` :

* ```listen```
* ```server_name```
* ```root```
* ```index```
* ```client_max_body_size```
* ```error_page```
* ```location```

The ```server``` block acts as a default configuration scope for its locations.

### Location context

the ```location``` block define behavior for a specific URI path

Syntax:

```
location <path> {
	allowed_methods GET POST;
	autoindex off;
}
```

Allowed directives inside ```location```:

* ```root```
* ```allowed_methods```
* ```autoindex```
* ```upload_path```
* ```cgi_extension```
* ```cgi_path```

## Inheritance rules

If a directive is not inside a ```location```, the value defined at hte ```server``` level is used.

If neither defines a value, a default internal value is applied.

## Syntax rules

* Matching ```{}``` braces
* Semicolons at the end of simple directives
* valid nesting (```location``` inside ```server``` only)
* No duplicate conflicting directives
* Valid numeric values (port, body size etc..)
* Comments beggining with ```#``` 

example: 

```
server {
    listen 8080;
    server_name localhost;

    root /var/www/html;
    index index.html index.htm;

    client_max_body_size 10M;

    error_page 404 /404.html;

    location / {
        allowed_methods GET POST;
        autoindex off;
    }

    location /images {
        root /var/www/assets;
        allowed_methods GET;
        autoindex on;
    }

    location /upload {
        allowed_methods POST;
        upload_path /var/www/uploads;
    }

    location /cgi-bin {
        allowed_methods GET POST;
        cgi_extension .py;
        cgi_path /usr/bin/python3;
    }
}

```