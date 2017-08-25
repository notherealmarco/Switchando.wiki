# Why do I need HTTPS?
Because somebody can intercept your requests and steal your password, better to stay safe 👍.

### So, how can I create a free SSL certificate?
You can use Let's Encrypt to generate your free SSL certificate

# Installing Cerbot

* If you don't have apache web server, install it: <code>sudo apt-get install apache2</code>
* Clone the Cerbot GitHub repo: <code>git clone https://github.com/certbot/certbot.git</code>
* You'll need a domain, if you don't have one, use one of multiple free domain registration services, or just use a dynamic DNS.
* Run the letsencrypt-auto script with <code>./letsencrypt-auto</code> and follow the setup, you'll have to put your e-mail and your subdomain (example house.fantasy2001.com).

And you'll have your brand new SSL certificate working and SSL enabled on your server.

So, how to configure apache2 to reverse-proxy the HomeAutomation's default HTTP server on 8080 port?

Here we go:
<pre>

&lt;VirtualHost *:443&gt;

ProxyPass / http://0.0.0.0:8080/
ProxyPassReverse / http://0.0.0.0:8080/

ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined

SSLCertificateFile /etc/letsencrypt/live/<b>your domain</b>/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/<b>your domain</b>/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf

ServerName <b>YOUR SUBDOMAIN</b>
&lt;/VirtualHost&gt;
</pre>

If you have the official client self-hosted, it's a good thing to put SSL also on it, here we go:
<pre>
&lt;VirtualHost *:443&gt;

ServerAdmin info@fantasy2001.com
DocumentRoot /var/www/html

ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined

SSLCertificateFile /etc/letsencrypt/live/<b>your domain</b>/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/<b>your domain</b>/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf

ServerName <b>YOUR SUBDOMAIN</b>
&lt;/VirtualHost&gt;
</pre>

You can change "/var/www/html" with the path where the web client is.
Note that you need 2 subdomains for both the virtual hosts.