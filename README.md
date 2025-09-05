Here's a complete guide to deploy a Dockerized React frontend web app on AWS EC2 with HTTPS, step-by-step, using Docker, Nginx, and Let's Encrypt (Certbot).

# ✅ OVERVIEW
Component	Purpose
React App	Frontend Web App
Docker	Containerized Deployment
Nginx	Reverse Proxy + HTTPS
Let's Encrypt	Free HTTPS SSL Certificates
EC2 Instance	Hosting Environment (Ubuntu)
🔧 STEP 1: PREPARE REACT APP FOR DOCKER

## 1.1 Create Dockerfile:

### Step 1: Build React app

```sh
FROM node:18 as build
WORKDIR /app
COPY . .
RUN npm install && npm run build
```

### Step 2: Serve with Nginx

```sh
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```


## 1.2 Create nginx.conf:

worker_processes 1;

events { worker_connections 1024; }

http {
    include mime.types;
    default_type application/octet-stream;
    sendfile on;
    keepalive_timeout 65;

    server {
        listen 80;
        server_name localhost;

        root /usr/share/nginx/html;
        index index.html index.htm;

        location / {
            try_files $uri /index.html;
        }
    }
}

# 🐳 STEP 2: DOCKERIZE REACT APP LOCALLY
```sh
docker build -t react-frontend .
```

Run locally to test (optional):
```sh
docker run -d -p 3000:80 react-frontend
```

# ☁️ STEP 3: SET UP EC2 INSTANCE
## 3.1 Launch EC2 Instance

OS: Ubuntu 22.04 LTS

Security Group:

HTTP (80)

HTTPS (443)

SSH (22)

## 3.2 SSH into EC2
```sh
ssh -i your-key.pem ubuntu@your-ec2-public-ip
```

## 3.3 Install Docker
```sh
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

# 🚀 STEP 4: DEPLOY APP ON EC2
## 4.1 Upload your React Docker project

You can:

Clone from GitHub:

```sh
git clone https://github.com/your/repo.git
cd repo
```

OR use scp to upload from local machine:
```sh
scp -i your-key.pem -r ./your-react-app ubuntu@your-ec2-ip:~/
```

## 4.2 Build and run Docker container
```sh
cd your-react-app
sudo docker build -t react-frontend .
sudo docker run -d -p 80:80 --name react-container react-frontend
```


Now your app is available at:
```sh
http://<your-ec2-public-ip>
```

# 🔐 STEP 5: ENABLE HTTPS WITH NGINX & CERTBOT
## 5.1 (OPTIONAL) Stop Docker container

We'll use system Nginx for HTTPS, not containerized Nginx:
```sh
sudo docker stop react-container
sudo docker rm react-container
```

## 5.2 Install Nginx + Certbot
```sh
sudo apt install -y nginx certbot python3-certbot-nginx
```

## 5.3 Move React build to Nginx web root

On local machine:
```sh
npm run build
scp -i your-key.pem -r build ubuntu@your-ec2-ip:~/react-build
```


On EC2:
```sh
sudo mv ~/react-build /var/www/react
sudo chown -R www-data:www-data /var/www/react
```

## 5.4 Configure Nginx
```sh
sudo nano /etc/nginx/sites-available/react
```


Paste:
```sh
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    root /var/www/react;
    index index.html;

    location / {
        try_files $uri /index.html;
    }
}
```


Enable and test config:
```sh
sudo ln -s /etc/nginx/sites-available/react /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

# 🔒 STEP 6: OBTAIN SSL CERTIFICATE (HTTPS)
## 6.1 Point Domain to EC2 Public IP

In your domain registrar, create an A record pointing yourdomain.com → your-ec2-ip.

## 6.2 Run Certbot
```sh
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```


Certbot will:

Obtain a free SSL certificate

Configure Nginx for HTTPS

Reload Nginx

Enable auto-renewal:

sudo systemctl enable certbot.timer

# ✅ STEP 7: TEST IT

Visit:
```sh
https://yourdomain.com
```


You should see your React frontend served over HTTPS with a valid SSL certificate. ✅

💡 BONUS: Want Docker + HTTPS?

To serve Dockerized app with HTTPS, you need a reverse proxy like Nginx or Traefik outside the Docker container. Ask me if you want that setup too.
