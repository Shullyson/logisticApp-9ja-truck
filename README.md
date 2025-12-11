# 9ja-Truck

A modern logistics platform connecting customers with verified drivers across Nigeria for reliable, affordable delivery and transportation services.

## 🚀 Features

### For Customers
- **Easy Job Creation**: Post delivery requests with detailed pickup and delivery information
- **Real-time Tracking**: Track your delivery in real-time with GPS location updates
- **Secure Payments**: Split payment system (50% commitment fee, 50% on delivery) via Paystack
- **Driver Ratings**: Rate and review drivers after job completion
- **Scheduled Deliveries**: Schedule pickups for future dates and times
- **Multiple Vehicle Types**: Choose from various vehicle types based on cargo needs

### For Drivers
- **Job Marketplace**: Browse and accept available delivery jobs in your area
- **Earnings Dashboard**: Track earnings, completed jobs, and performance metrics
- **Flexible Schedule**: Work when you want, set your availability status
- **Secure Payouts**: Automated payouts at job completion milestones
- **Profile Verification**: KYC verification system for trust and credibility
- **Location-based Matching**: Get matched with nearby delivery requests

### Platform Features
- **RESTful API**: Comprehensive REST API with JWT authentication
- **Admin Dashboard**: Django admin for managing users, jobs, and platform settings
- **Email Notifications**: Automated emails for account verification, job updates, and more
- **Azure Blob Storage**: Secure cloud storage for profile photos and documents
- **Rating System**: Two-way rating system for drivers and customers
- **Job Status Tracking**: Complete job lifecycle from pending to completed/cancelled
- **Payment Integration**: Paystack payment gateway integration
- **Responsive Design**: Mobile-friendly web interface with Bootstrap 5

## 🛠️ Tech Stack

### Backend
- **Framework**: Django 5.2.9
- **API**: Django REST Framework 3.16.1
- **Authentication**: JWT (djangorestframework-simplejwt 5.5.1)
- **Database**: PostgreSQL
- **File Storage**: Azure Blob Storage
- **Payment**: Paystack API integration
- **Email**: SMTP (configurable)

### Frontend
- **Templates**: Django Templates with Bootstrap 5
- **Styling**: Bootstrap 5 CSS framework
- **JavaScript**: jQuery, Select2

### Deployment
- **Hosting**: Vercel (serverless)
- **Static Files**: WhiteNoise
- **Runtime**: Python 3.9

## 📋 Prerequisites

- Python 3.9 or higher
- PostgreSQL 12 or higher
- Azure Storage Account (for media files)
- Paystack Account (for payments)
- SMTP Email Server (for notifications)

## 🔧 Installation

### 1. Clone the repository
```bash
git clone 
cd 
```

### 2. Create virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Environment Configuration
Create a `.env` file in the project root:

```env
# Django
SECRET_KEY=your-secret-key-here
DEBUG=True

# Database
POSTGRES_DB=9ja-Truck
POSTGRES_USER=postgres
POSTGRES_PASSWORD=yourpassword
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

# Azure Storage
AZURE_ACCOUNT_NAME=your-storage-account
AZURE_ACCOUNT_KEY=your-storage-key
AZURE_CONTAINER=media

# Email Configuration
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
EMAIL_USE_TLS=True
DEFAULT_FROM_EMAIL=noreply@9ja-truck.com

# Frontend URL (for email links)
FRONTEND_URL=http://localhost:8000

# CORS & CSRF
CORS_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
CSRF_ORIGINS=http://localhost:3000,http://127.0.0.1:3000

# Paystack (optional for local dev)
PAYSTACK_SECRET_KEY=your-paystack-secret-key
PAYSTACK_PUBLIC_KEY=your-paystack-public-key
```

### 5. Database Setup
```bash
# Create PostgreSQL database
createdb 9ja-Truck

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser
```

### 6. Load Initial Data (Optional)
```bash
# Load vehicle types and pricing configurations
python manage.py loaddata apps/configurations/fixtures/vehicle_types.json
```

### 7. Run Development Server
```bash
python manage.py runserver
```

Visit `http://localhost:8000` to access the application.

## 📁 Project Structure

```
truckapp/
├── apps/
│   ├── api/              # API endpoints and views
│   │   ├── auth/         # Authentication endpoints
│   │   ├── users/        # User management endpoints
│   │   ├── jobs/         # Job/delivery endpoints
│   │   ├── payments/     # Payment endpoints
│   │   ├── ratings/      # Rating endpoints
│   │   ├── notifications/# Notification endpoints
│   │   └── configurations/# Configuration endpoints
│   ├── core/             # Core app (base models, utilities)
│   ├── users/            # User models (Customer, Driver)
│   ├── jobs/             # Job models and logic
│   ├── payments/         # Payment and payout models
│   ├── ratings/          # Rating system
│   ├── notifications/    # Notification system
│   ├── configurations/   # Vehicle types, pricing, settings
│   └── pages/            # Frontend pages (landing, docs)
├── core/                 # Django project settings
│   ├── settings.py       # Main settings
│   ├── urls.py           # Root URL configuration
│   └── wsgi.py           # WSGI application
├── templates/            # HTML templates
│   ├── base.html         # Base template
│   ├── includes/         # Reusable components (navbar, footer)
│   ├── pages/            # Public pages (index, API docs)
│   ├── emails/           # Email templates
│   └── errors/           # Error pages (403, 404, 500)
├── staticfiles/          # Collected static files
├── manage.py             # Django management script
├── requirements.txt      # Python dependencies
└── vercel.json           # Vercel deployment config
```

## 🔑 API Documentation

### Authentication
All API endpoints require JWT authentication except registration and login.

**Get Access Token:**
```bash
POST /api/auth/login/
Content-Type: application/json

{
  "phone_number": "+2348012345678",
  "password": "your-password"
}
```

**Use Token:**
```bash
Authorization: Bearer your-access-token
```

### Key Endpoints

#### Authentication
- `POST /api/auth/register/` - Register new user
- `POST /api/auth/login/` - Login and get tokens
- `POST /api/auth/refresh/` - Refresh access token
- `POST /api/auth/verify-email/` - Verify email with code
- `POST /api/auth/forgot-password/` - Request password reset
- `POST /api/auth/reset-password/` - Reset password with token

#### Jobs
- `GET /api/jobs/` - List all jobs
- `POST /api/jobs/` - Create new job
- `GET /api/jobs/{id}/` - Get job details
- `PATCH /api/jobs/{id}/` - Update job
- `POST /api/jobs/{id}/accept/` - Driver accepts job
- `POST /api/jobs/{id}/confirm-pickup/` - Confirm pickup
- `POST /api/jobs/{id}/mark-delivered/` - Mark as delivered
- `POST /api/jobs/{id}/complete/` - Customer confirms completion
- `POST /api/jobs/{id}/cancel/` - Cancel job

#### Payments
- `GET /api/payments/` - List payments
- `POST /api/payments/initialize/` - Initialize payment
- `POST /api/payments/verify/` - Verify payment callback

#### Ratings
- `GET /api/ratings/` - List ratings
- `POST /api/ratings/` - Create rating
- `GET /api/ratings/driver/{id}/` - Get driver ratings

#### Users
- `GET /api/users/profile/` - Get current user profile
- `PATCH /api/users/profile/` - Update profile
- `POST /api/users/upload-photo/` - Upload profile photo

Visit `/api/docs/` for full interactive API documentation (Swagger UI).

## 🗄️ Database Models

### Core Models

**User** - Extended Django user with customer/driver types
- UUID primary key
- User type (customer, driver, admin)
- Phone and email verification
- Profile photo (Azure Blob URL)

**CustomerProfile** - Customer-specific data
- Address information
- KYC status and verification
- Total jobs and average rating

**DriverProfile** - Driver-specific data
- License information and photos
- Vehicle details (type, make, model, plate)
- Availability status and location
- Job statistics (total, completed, cancelled)

**Job** - Delivery/logistics job
- Job number (unique identifier)
- Customer and driver references
- Pickup and delivery locations (with GPS coordinates)
- Job status tracking (pending → completed)
- Pricing breakdown (base, final, platform fee, driver earnings)
- Timestamps for all status changes

**Payment** - Payment transactions
- Payment reference and Paystack integration
- Payment type (commitment fee, final payment, refund)
- Status tracking (pending → completed/failed)
- Webhook callback data

**Rating** - Two-way rating system
- Overall rating (1-5 stars)
- Category ratings (professionalism, timeliness, vehicle condition)
- Review text
- Visibility controls

**VehicleType** - Configuration for vehicle types
- Name, description, icon
- Base price per km
- Weight capacity limits
- Active status

## 🚀 Deployment

### Vercel Deployment

1. **Install Vercel CLI**
```bash
npm i -g vercel
```

2. **Login to Vercel**
```bash
vercel login
```

3. **Deploy**
```bash
vercel --prod
```

4. **Configure Environment Variables**
Add all `.env` variables in Vercel dashboard under Settings → Environment Variables.

5. **Update Allowed Hosts**
Add your Vercel domain to `ALLOWED_HOSTS` in `settings.py`.

### Database Migration on Vercel
```bash
# Run migrations remotely
vercel env pull .env.production
python manage.py migrate --settings=core.settings
```

## 🔒 Security Features

- JWT token-based authentication
- Password hashing with Django's PBKDF2
- CSRF protection
- XSS protection headers
- Content type sniffing protection
- HTTPS enforcement in production
- HSTS headers
- Secure cookie flags
- Azure Blob Storage for secure file uploads
- KYC verification system

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- Django and Django REST Framework communities
- Bootstrap team for the UI framework
- Azure for cloud storage services
- Paystack for payment processing
- All contributors to the open-source libraries used in this project