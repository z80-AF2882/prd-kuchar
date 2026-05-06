FROM php:8.3-apache

# Enable .htaccess / mod_rewrite
RUN a2enmod rewrite

# Allow .htaccess overrides in the web root
RUN sed -ri 's/AllowOverride None/AllowOverride All/g' /etc/apache2/apache2.conf

# Optional but useful: show PHP errors during development
RUN { \
    echo "display_errors=On"; \
    echo "error_reporting=E_ALL"; \
  } > /usr/local/etc/php/conf.d/dev.ini

WORKDIR /var/www/html