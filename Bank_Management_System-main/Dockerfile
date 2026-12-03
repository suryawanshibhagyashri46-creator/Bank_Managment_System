# Use official lightweight Python 3.11 image
FROM python:3.11-slim

# Set environment variables to prevent Python from writing .pyc files and buffering stdout
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Set the working directory inside the container
WORKDIR /app

# Copy the application files into the container
COPY banking.py database.py main.py ./

# (Optional) Uncomment the lines below if you add a requirements.txt file later
# COPY requirements.txt .
# RUN pip install --no-cache-dir -r requirements.txt

# Run the application
CMD ["python", "main.py"]
