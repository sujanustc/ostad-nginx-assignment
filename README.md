# 🚀 Module 3 Assignment

## Nginx Web Server with HTTPS, SSL & Reverse Proxy

| | |
| :--- | :--- |
| **Stack** | Nginx · OpenSSL · Node.js · PM2 · AWS EC2 |
| **Focus** | Static site · Self-signed HTTPS · Reverse proxy |

---

## Contents

| Section | What you’ll do |
| :------ | :------------- |
| [**Objective**](#objective) | Goals of the assignment |
| [**Part 1**](#part-1-basic-setup) | System prep, Nginx, static HTML |
| [**Part 2**](#part-2-ssl-setup) | SSL directory & certificate |
| [**Part 3**](#part-3-nginx-configuration) | Nginx server blocks & enable site |
| [**Part 4**](#part-4-reverse-proxy-backend) | Node backend & PM2 |
| [**Part 5**](#part-5-testing) | `nginx -t`, reload, security group |
| [**Testing results**](#testing-results) | URLs & screenshots |
| [**Project structure**](#project-structure) | Repo layout |
| [**Notes & conclusion**](#important-notes) | Warnings & summary |

---

## 📌 Objective

Set up a secure production-like web server using **Nginx on Linux** with:

* Static website hosting
* HTTPS using self-signed SSL (OpenSSL)
* HTTP → HTTPS auto redirect
* Reverse proxy to backend (port 3000)

---

## 🧩 Part 1: Basic Setup

### 🔹 Update System

```bash
sudo apt update && sudo apt upgrade -y
```

### 🔹 Install Nginx & OpenSSL

```bash
sudo apt install nginx openssl -y
```

### 🔹 Start & Enable Nginx

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

### 🔹 Create Project Directory

```bash
sudo mkdir -p /var/www/secure-app
```

### 🔹 Create HTML File

```bash
sudo nano /var/www/secure-app/index.html
```

### HTML Content:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Secure App</title>
</head>
<body>
    <h1>Secure Server Running via Nginx</h1>
</body>
</html>
```

---

## 🔐 Part 2: SSL Setup

### 🔹 Create SSL Directory

```bash
sudo mkdir -p /etc/nginx/ssl
```

### 🔹 Generate Self-Signed SSL Certificate (365 Days)

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/nginx/ssl/secure-app.key \
-out /etc/nginx/ssl/secure-app.crt
```

📌 Note:

* Common Name (CN) = **52.221.222.80**

---

## ⚙️ Part 3: Nginx Configuration

### 🔹 Create Config File

```bash
sudo nano /etc/nginx/sites-available/secure-app
```

### 🔹 Nginx Configuration

```nginx
# HTTP → HTTPS Redirect
server {
    listen 80;
    server_name _;

    return 301 https://$host$request_uri;
}

# HTTPS Server
server {
    listen 443 ssl;
    server_name _;

    ssl_certificate /etc/nginx/ssl/secure-app.crt;
    ssl_certificate_key /etc/nginx/ssl/secure-app.key;

    root /var/www/secure-app;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Reverse Proxy to Backend
    location /api/ {
        proxy_pass http://localhost:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 🔹 Enable Config

```bash
sudo ln -s /etc/nginx/sites-available/secure-app /etc/nginx/sites-enabled/
```

### 🔹 Remove Default Config

```bash
sudo rm /etc/nginx/sites-enabled/default
```

---

## 🔁 Part 4: Reverse Proxy Backend

### 🔹 Install Node.js

```bash
sudo apt install nodejs npm -y
```

### 🔹 Create Backend Server

```bash
nano server.js
```

### Backend Code:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('Backend Running via Nginx Reverse Proxy\n');
});

server.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

### 🔹 Run Backend using PM2

#### Install PM2

```bash
sudo npm install -g pm2
```

#### Start Server

```bash
pm2 start server.js --name secure-backend
```

#### Enable Auto Start

```bash
pm2 startup
pm2 save
```

---

## 🧪 Part 5: Testing

### 🔹 Test Nginx Config

```bash
sudo nginx -t
```

### 🔹 Reload Nginx

```bash
sudo systemctl reload nginx
```

### 🔹 AWS Security Group Configuration

Allow:

| Type  | Port |
| ----- | ---- |
| HTTP  | 80   |
| HTTPS | 443  |

---

## 🌐 Testing Results

Tests using public IP **52.221.222.80**.

### 🔹 HTTP → HTTPS Redirect

```
http://52.221.222.80
```

➡ Redirects to:

```
https://52.221.222.80
```

📸 Screenshot:
![HTTP to HTTPS Redirect](./screenshots/redirect.png)

### 🔹 HTTPS Working

```
https://52.221.222.80
```

📌 Note: Browser shows warning due to self-signed SSL.

📸 Screenshot:
![HTTPS Working](./screenshots/https.png)

### 🔹 Backend via Nginx Reverse Proxy

```
https://52.221.222.80/api/
```

Expected Output:

```
Backend Running via Nginx Reverse Proxy
```

📸 Screenshot:
![Backend Running](./screenshots/backend.png)

---

## 📦 Project Structure

```
.
├── server.js
├── README.md
└── screenshots
    ├── redirect.png
    ├── https.png
    └── backend.png
```

---

## ⚠️ Important Notes

* Self-signed SSL is used for demonstration purposes
* Browsers will show a **"Not Secure" warning**
* In production, a trusted SSL certificate should be used (e.g., Let's Encrypt)

---

## ✅ Conclusion

Successfully implemented:

✔ Static website hosting using Nginx  
✔ HTTPS with self-signed SSL  
✔ HTTP → HTTPS redirection  
✔ Reverse proxy to Node.js backend  
✔ Production-like server setup on AWS EC2  

---

## 🔗 GitHub Repository

👉 https://github.com/sujanustc/ostad-nginx-assignment

---
