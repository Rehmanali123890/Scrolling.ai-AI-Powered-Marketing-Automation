# 🚀 Scrolling.ai – AI-Powered TikTok Marketing Automation Platform

Scrolling.ai is an AI-powered marketing platform designed to help brands create, automate, and publish TikTok-style marketing content for Gen Z-focused campaigns. The platform supports creative content generation, campaign automation, payment workflows, media processing, and cloud-based backend operations.

## 🌟 Project Overview

This project combines AI content generation, marketing automation, payment processing, and scalable backend workflows into one web platform.

As a **Full-Stack / Python Developer**, I contributed to backend development, API integrations, asynchronous task processing, frontend integration, cloud deployment, and third-party service integration.

The platform helps users generate marketing videos, product demo content, AI-powered visuals, hooks, avatars, and automated campaign content through a modern web interface.

## 🔗 Live Project

https://scrolling.ai/

## 👨‍💻 My Role

**Full-Stack / Python Developer**

## 🛠️ Tech Stack

### Backend

* Python
* Django
* Celery
* Redis
* PostgreSQL

### Frontend

* React JS
* JavaScript
* HTML5
* CSS3

### Cloud & Deployment

* AWS EC2
* Hetzner Bucket Storage
* PostgreSQL
* Redis

### AI & Media Integrations

* OpenAI
* RunwayML
* ImagineArt

### Payments

* Stripe

## ✨ Key Features

* AI-powered TikTok content generation
* Product demo video workflows
* UGC-style marketing content generation
* AI image slideshow generation
* AI avatar-based video workflows
* Viral hook generation
* Greenscreen meme-style video workflows
* Automated campaign creation and scheduling
* Stripe-based payment integration
* Asynchronous media-processing workflows using Celery and Redis
* Cloud-based deployment using AWS EC2
* Media/file storage using Hetzner Bucket Storage
* PostgreSQL-backed data management
* React-based user interface integration

## 💼 My Contributions

* Developed backend features using Python and Django.
* Built API-based communication between the Django backend and React frontend.
* Implemented asynchronous task workflows using Celery and Redis.
* Integrated AI services including OpenAI, RunwayML, and ImagineArt for content and media generation workflows.
* Worked with PostgreSQL for structured data storage and application data handling.
* Integrated Stripe payment workflows for platform monetization.
* Supported cloud deployment and backend hosting using AWS EC2.
* Worked with Hetzner Bucket Storage for media and file handling.
* Helped build scalable backend workflows for marketing automation and creative content generation.
* Debugged, tested, and improved backend processes for reliability and performance.

## 📈 Project Impact

Built and supported an AI-powered marketing platform that automates creative content generation, campaign workflows, payments, and cloud-based backend operations for Gen Z-focused marketing.

## 🧩 Architecture Overview

The platform follows a full-stack architecture with a React frontend, Django backend, asynchronous Celery workers, Redis task queue, PostgreSQL database, AI/media APIs, Stripe payment workflows, and cloud deployment infrastructure.

```text
User Interface
React JS
   |
   v
Backend API
Django / Python
   |
   |---- PostgreSQL
   |---- Redis
   |---- Celery Workers
   |---- Stripe API
   |---- OpenAI API
   |---- RunwayML API
   |---- ImagineArt API
   |---- Hetzner Bucket Storage
   |
   v
Deployment
AWS EC2
```

## 📁 Suggested Folder Structure

```text
scrolling-ai/
│
├── backend/
│   ├── apps/
│   ├── config/
│   ├── requirements.txt
│   ├── manage.py
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── .env.example
│
├── docs/
│   ├── architecture.md
│   └── deployment.md
│
└── README.md
```

## 🔐 Environment Variables

Create a `.env` file in the backend directory and add the required credentials.

```env
DJANGO_SECRET_KEY=
DJANGO_DEBUG=
DATABASE_URL=
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_HOST=
POSTGRES_PORT=

REDIS_URL=
CELERY_BROKER_URL=
CELERY_RESULT_BACKEND=

OPENAI_API_KEY=
RUNWAYML_API_KEY=
IMAGINEART_API_KEY=

STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=

HETZNER_BUCKET_NAME=
HETZNER_ACCESS_KEY=
HETZNER_SECRET_KEY=
```

## ⚙️ Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/scrolling-ai.git
cd scrolling-ai
```

### 2. Backend setup

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

For Windows:

```bash
venv\Scripts\activate
```

### 3. Start Celery worker

```bash
celery -A config worker --loglevel=info
```

### 4. Start Redis

```bash
redis-server
```

### 5. Frontend setup

```bash
cd frontend
npm install
npm start
```

## 🔌 Main Backend Responsibilities

* User and campaign data handling
* AI content generation workflows
* Video and media generation task handling
* Stripe payment processing
* Background task execution with Celery
* Redis-based queue handling
* PostgreSQL data storage
* Cloud media storage integration
* API communication with React frontend

## 🤖 API & Service Integrations

### OpenAI

Used for text generation, hook generation, prompt-based workflows, and content automation logic.

### RunwayML

Used for AI-powered media and video generation workflows.

### ImagineArt

Used for image generation and creative media workflows.

### Stripe

Used for payment processing, subscription workflows, and transaction handling.

### Hetzner Bucket Storage

Used for storing generated media files, assets, and content outputs.

## ☁️ Deployment

The backend was deployed using AWS EC2. The deployment process involved configuring the server environment, installing dependencies, setting environment variables, managing background workers, connecting Redis/PostgreSQL, and ensuring the application services run reliably.

Recommended production setup:

```text
AWS EC2
Nginx
Gunicorn
Django
Celery Worker
Redis
PostgreSQL
Hetzner Bucket Storage
```

## 🖼️ Screenshots

Add project screenshots here:

```markdown
![Dashboard Screenshot](./screenshots/dashboard.png)
![Campaign Workflow](./screenshots/campaign-workflow.png)
![AI Content Generation](./screenshots/content-generation.png)
```

## 📚 What I Learned

* Building scalable backend workflows for AI-powered applications
* Managing asynchronous media-processing tasks using Celery and Redis
* Integrating multiple AI APIs into a production-style platform
* Handling payment workflows using Stripe
* Connecting React frontend interfaces with Django backend APIs
* Deploying and maintaining backend services on AWS EC2
* Working with cloud storage for generated media files

## 🏷️ Project Category

AI Marketing Platform / Marketing Technology / Full-Stack Web Application

## 🧠 Project Headline

Scrolling.ai – AI-Powered TikTok Marketing Automation Platform

## 📝 Short Description

Scrolling.ai is an AI-powered Gen Z marketing platform that automates TikTok content creation and publishing, helping brands generate product demo videos, viral hooks, slideshows, avatars, and campaign content at scale.

## 🎯 One-Line Impact

Built and supported an AI-powered marketing platform that automates creative content generation, campaign workflows, payments, and cloud-based backend operations for Gen Z-focused marketing.

## 👤 Author

**Rehman Ali**
Full-Stack / Python Developer
Frankfurt am Main, Germany

* LinkedIn: https://www.linkedin.com/in/rehman-ali-a62276260/
* GitHub: https://github.com/Rehmanali123890
* Email: [rehmandev123@gmail.com](mailto:rehmandev123@gmail.com)

## ⚠️ Disclaimer

This README is prepared for portfolio and professional presentation purposes. Sensitive credentials, private source code, production secrets, and internal business logic should not be committed to the public repository.
