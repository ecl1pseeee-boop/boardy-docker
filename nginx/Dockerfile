FROM nginx:latest


# УДАЛЯЕМ стандартный конфиг, чтобы он не мешал
RUN rm /etc/nginx/conf.d/default.conf
# Копируем файлы конфигурации в папку conf.d
COPY ./conf.d/ /etc/nginx/conf.d/

# Создаем директорию для логов
RUN mkdir -p /var/log/nginx && \
    touch /var/log/nginx/boardy-api-access.log \
          /var/log/nginx/boardy-api-error.log \
          /var/log/nginx/boardy-access.log \
          /var/log/nginx/boardy-error.log

# Открываем порты (80 для PHP/Сайта, 8000 для FastAPI)
EXPOSE 80 8000

# Запускаем Nginx
CMD ["nginx", "-g", "daemon off;"]