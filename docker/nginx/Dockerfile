
# Imagen ligera de nginx
FROM nginx:alpine

# Configuración del servidor
COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf

# Archivos puublicos de Laravel
COPY ecomerce-api/public /var/www/html/public

EXPOSE 80
