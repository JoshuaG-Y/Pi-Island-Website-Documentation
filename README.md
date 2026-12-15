# Pi Island Website

User: `student`  
App directory: `/home/student/www`  
Virtual environment: `/home/student/www/venv`  
Service: `flasktest.service`  
Socket: `/home/student/www/flasktest.sock`

## Raspberry Pi setup

### 1. Install required packages

```bash
sudo apt update
sudo apt install -y git curl python3 python3-venv python3-pip python3-dev build-essential nginx
```

### 2. Create the app directory and clone the repository

```bash
sudo mkdir -p /home/student/www
sudo chown student:student /home/student/www
sudo -u student git clone <repository-url> /home/student/www
```

### 3. Create the virtual environment and install dependencies

```bash
cd /home/student/www
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

### 4. Set up the systemd service

```bash
sudo cp /home/student/www/flasktest.service /etc/systemd/system/flasktest.service
sudo systemctl daemon-reload
sudo systemctl enable --now flasktest
```

### 5. Set up Nginx

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo cp /home/student/www/nginx-flasktest.conf /etc/nginx/sites-available/flasktest
sudo ln -s /etc/nginx/sites-available/flasktest /etc/nginx/sites-enabled/flasktest
sudo nginx -t
sudo systemctl reload nginx
```

### 6. Check that everything is running

```bash
systemctl status flasktest
systemctl status nginx
```

test gunicorn directly as nginx's user then test the same page through Nnginxginx:

```bash
sudo -u www-data curl -I --unix-socket /home/student/www/flasktest.sock http://localhost/
curl -I http://localhost/
```

## Update the app

```bash
cd /home/student/www
git pull
venv/bin/pip install -r requirements.txt
sudo systemctl restart flasktest
```

If `flasktest.service` changed, replace the restart command with:

```bash
sudo cp /home/student/www/flasktest.service /etc/systemd/system/flasktest.service
sudo systemctl daemon-reload
sudo systemctl restart flasktest
```
