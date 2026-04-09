FROM python:3.11-slim

# Чтобы логи не застревали в буфере и сразу выводились в терминал
ENV PYTHONUNBUFFERED=1

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем зависимости
COPY requirements.txt .

# Устанавливаем библиотеки
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Копируем файлы из локальной папки fast-api в папку /app контейнера
COPY . .

# Запуск контейнера
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]