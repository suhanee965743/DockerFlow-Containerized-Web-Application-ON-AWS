# 🐳 **DockerFlow – Containerized Web Application ON AWS**

## 📌 **Project**

 Summary DockStack is a containerized web application deployed on AWS EC2 using Docker and Docker Compose. The application consists of separate Proxy, Frontend, Backend, and MySQL containers. Docker Compose manages the containers, networking, service dependencies, health checks, and persistent database storage. The application provides user registration, login, dashboard, and logout functionality.

## 🏗️ **Architecture**

![](./image/Architecture%20doc.png)

## 🛠 **Technologies Used**
- AWS EC2
- Docker
- Docker Compose
- Nginx
- Frontend
- Backend
- MySQL 8.4
- Node.js 22 Alpine
- Python 3.12 Slim
- Amazon Linux
- Networking 
- Volumes
- Health Checks

## 🐳 **Docker Services**

### 🔀  **Proxy**
 
 The Nginx Proxy acts as the entry point for the application. Exposes the application on **port 80** Routes requests to the application services Runs in a separate Docker container

### 💻 **Frontend**
 
 The frontend provides the user interface for: Login Create Account Dashboard Logout The frontend is built using a **Node.js 22 Alpine** environment and served through Nginx.

 ### ⚙ **Backend**
 
  The backend handles: Application logic User authentication User registration Database communication The backend runs using **Python 3.12 slim**



### 🐬 **MySQL 8.4**

  The database service uses MySQL 8.4 to store application data. MySQL is configured with: Database credentials through environment variables Initialization SQL script Health check Persistent Docker volume

  ### 🔗 **Docker Networking**

  The project uses two separate Docker bridge networks:
   - web-network :
   - ├── Proxy
- ├── Frontend
- └── Backend
- db-network :
- ├── Backend 
- └── MySQL 

The backend is connected to both networks so it can communicate with the frontend-facing services and the database. 

### ✅ **MySQL Health Check**

MySQL Health Check MySQL is configured with a health check to verify that the database is ready to accept connections. **healthcheck: test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u${MYSQL_USER}", "p${MYSQL_PASSWORD}"] interval: 5s timeout: 5s retries: 20** The backend depends on the database health status: depends_on: db: condition: service_healthy This ensures that the backend waits until MySQL becomes healthy.

### 🔐 **Persistent Database Storage**
 
 MySQL data is stored using a Docker named volume:
  - volumes:
    - mysql_data:
  - The volume is mounted at:
    - /var/lib/mysql This provides persistent storage for the MySQL database.

### ⚙ **Environment Configuration**

The project uses environment variables for MySQL configuration. **Example: MYSQL_ROOT_PASSWORD= MYSQL_DATABASE=registration_db MYSQL_USER= MYSQL_PASSWORD=** The backend uses these values to connect with the MySQL service. Note: Never upload actual passwords or sensitive credentials to GitHub.

## 🖥️ Deployment on AWS EC2

**Step 1**: Launch EC2 Instance and Connect to EC2
```
ssh -i "suhanee -key.pem" ec2-user@ec2-54-226-110-65.compute-1.amazonaws.com
```
**Step 2** : Install Docker

 ```
 sudo yum update -y
 sudo yum install docker -y
 sudo systemctl start docker 
 sudo systemctl enable docker
 sudo usermod -aG docker ec2-user
```
 ![](./image/D-1.png)
![](./image/D-2.png)
![](./image/D-3.png)

Reconnect to the EC2 instance after adding the user to the Docker group.

**Step 3** : Clone Repository

Install git :
``` 
sudo yum install git -y
```
![](./image/D-4.png)
![](./image/D-5.png)

Clone project repository:
```
git clone <YOUR-REPOSITORY-URL>
```
![](./image/D-6.png)

**Step 4** : Configure Environment Variables 

Check hidden files: ls -a
![](./image/D-7.png)

Edit the environment variables:

```
vim .env
```
Configure the required database credentials such as:

![](./image/D-8.png)

**Step 5** : Write Docker Compose File Write a docker-compose.yml file in the project root directory. 
```
vim docker-compose.yml
```
 The Docker Compose file is used to define and manage all application services:
  - **NGINX** – Reverse proxy 
  - **React** – Frontend 
  - **Flask** –  Backend API 
  - **MySQL** – Database

![](./image/D-9.png)
![](./image/D-10.png)

  **Step 6** : Building and Starting Containers 
  Build all images and start the complete application stack.
 ``` 
 docker-compose up -d
```
       
Verify:

 Ensure all containers are running and healthy:
![](./image/D-11.png)
![](./image/D-12.png)
![](./image/D-13.png) 
![](./image/D-14.png)
![](./image/D-15.png)

**Step 7** : Accessing the Application Open the application in the browser.
```
http://<EC2-Public-IP>
```
![](./image/D-16.png)
![](./image/D-17.png)
![](./image/D-18.png)
![](./image/D-19.png)


## **Project Outcome**:

Successfully deployed a containerized web application on AWS EC2 with Docker Compose, providing reliable user registration, login, dashboard, and logout functionality with persistent MySQL storage.

## **Author**

 **Suhanee Waghode**

  Cloud & DevOps Engineer | AWS | Docker | Linux