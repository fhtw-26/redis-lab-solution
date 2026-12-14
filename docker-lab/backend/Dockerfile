FROM python:3.11-slim

ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy only application files; credentials and generated images stay out of the image.
COPY app.py dependencies.py gpt_service.py worker.py profanity_prompt.txt ./
COPY image_generator/ ./image_generator/
COPY routes/ ./routes/
RUN mkdir -p /app/images

EXPOSE 8000
CMD ["python", "-m", "uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
