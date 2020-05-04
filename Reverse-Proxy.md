# Reverse Proxy
1. **Nginx** is being used as a reverse proxy server for all the platform services.
2. It is also provisioned to serve static contents such as *list of holidays* and *wfh/leave policies*.

<br/>

## Install
  ```
  $ sudo apt update
  $ sudo apt intall nginx
  $ sudo systemctl status nginx
  ```

<br/>

## Configure
1. Configure a new site `intimations.glassbeam.com` under `/etc/nginx/sites-available` with the following configurations:
  ```
  server {
      listen 80;
  
      location ^~ /assets {
          root  /var/www/intimations;
      }

      location ^~ /api/employees {
          proxy_pass http://localhost:53823;
      }

      location ^~ /api/holidays {
          proxy_pass http://localhost:53358;
      }

      location ^~ /api/passwordless {
	  proxy_pass http://localhost:60926;
      }

      location ^~ /api/notifier {
          proxy_pass http://localhost:3000;
      }
  }
  ```

<br/>

2. Create a `default` soft link under `/etc/nginx/sites-enabled` like so:
  ```
  $ ln -s /etc/nginx/sites-available/intimations.glassbeam.com default
  ```

<br/>

3. Copy static content to `/var/www/intimations/assets`
  ```
  $ pwd
  /var/www/intimations/assets

  $ ls
  holidays.pdf  wfh-policy.pdf  leave-policy.pdf
  ```

  **Note:** Please make sure that the files are named as is. 

<br/>

## Verify
1. Restart nginx with new configurations
  ```
  sudo systemctl restart nginx
  ```

<br/>

2. See if the resources are accessible at `http://localhost/assets/holidays.pdf`, etc.
