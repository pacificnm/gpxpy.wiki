## 1. ✅ Create a .devcontainer folder
Inside your project root:
```
.devcontainer/
├── devcontainer.json
└── Dockerfile
```

## 2. 📄 devcontainer.json
```
{
  "name": "GPX Py Dev",
  "build": {
    "dockerfile": "Dockerfile",
    "context": ".."
  },
  "settings": {
    "terminal.integrated.defaultProfile.linux": "bash"
  },
  "extensions": [
    "ms-python.python@2024.6.0",
    "ms-python.vscode-pylance@2024.6.0",
    "batisteo.vscode-django"
  ],
  "forwardPorts": [
    8000
  ],
  "postCreateCommand": "./start.sh"
}
```

### 3. 📄 Dockerfile
```
FROM python:3.11-slim

# System packages
RUN apt-get update && apt-get install -y \
    build-essential \
    libpq-dev \
    git \
    && rm -rf /var/lib/apt/lists/*

# Install pipenv, or keep using requirements.txt
WORKDIR /workspace
COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt
```
## 4. ✅ requirements.txt (example)
```
Django>=4.2
psycopg2-binary
eyed3
python-dotenv
```

5. ▶️ Starting the Dev Server
Once Codespaces opens:
```
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```
There is also a start.sh script that starts the webserver at container boot up
```
#!/bin/bash

echo "Running Django development server on http://localhost:8000"
python manage.py runserver 0.0.0.0:8000
```

Visit http://localhost:8000 in the Codespace browser preview.