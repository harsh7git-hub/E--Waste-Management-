# E-Waste Management System

## Overview
E-Waste Management System is a comprehensive web-based platform designed to simplify the electronic waste collection and recycling process. This platform connects users with certified recycling facilities and provides a seamless experience for responsible e-waste disposal.

## Problem Statement
Electronic waste (e-waste) has become one of the fastest-growing environmental challenges due to:
- Rapid technological advancement leading to frequent device upgrades
- Most users being unaware of how or where to safely discard old electronics
- Improper disposal causing harmful environmental effects
- Loss of valuable recyclable materials

## Solution
E-Waste Hub provides a comprehensive web-based system that:
- Simplifies the e-waste collection process
- Connects users with certified recycling facilities
- Offers free pickup services from their location
- Ensures responsible and environment-friendly recycling
- Tracks and reports on recycling efforts

## Features

### User Features
- **User Registration & Authentication**: Secure sign-up and login system
- **Report E-Waste**: Easy-to-use form to report electronic waste items
- **Track Pickups**: Monitor the status of scheduled pickups
- **View Facilities**: Browse certified recycling facilities
- **Responsive Dashboard**: Personalized dashboard showing all reported items and statistics
- **Search Functionality**: Search and filter e-waste items by category or description

### Admin Features
- **Manage Pickups**: Review and schedule pending pickup requests
- **User Management**: Manage user accounts and permissions
- **Facility Management**: Add and manage recycling facilities
- **Analytics Dashboard**: View overall statistics and reports
- **Full Admin Panel**: Django admin panel for complete system management

### Technical Features
- **Attractive Header & Footer**: Professional navigation with quick links
- **Database Storage**: SQLite database for storing all information
- **Bootstrap 5**: Responsive design that works on all devices
- **Form Validation**: Client-side and server-side validation
- **User Authentication**: Secure login system with Django Auth

## Technology Stack
- **Backend**: Django 4.2.0
- **Frontend**: HTML5, CSS3, Bootstrap 5
- **Database**: SQLite3
- **JavaScript**: Bootstrap JavaScript for interactivity
- **Icons**: Font Awesome 6.4.0

## Project Structure
```
ewaste_management/
├── ewaste/                      # Main application
│   ├── models.py               # Database models
│   ├── views.py                # Views and logic
│   ├── forms.py                # Django forms
│   ├── urls.py                 # URL routing
│   ├── admin.py                # Admin configuration
│   └── migrations/             # Database migrations
├── ewaste_project/             # Project settings
│   ├── settings.py             # Django settings
│   ├── urls.py                 # Main URL routing
│   └── wsgi.py                 # WSGI configuration
├── templates/                  # HTML templates
│   ├── base.html               # Base template with header/footer
│   ├── home.html               # Homepage
│   ├── about.html              # About page
│   ├── how_it_works.html       # How it works page
│   ├── facilities.html         # Recycling facilities
│   ├── contact.html            # Contact/feedback page
│   ├── signup.html             # User registration
│   ├── registration/login.html # Login page
│   ├── dashboard.html          # User dashboard
│   ├── report_ewaste.html      # Report e-waste form
│   ├── my_items.html           # User's items list
│   ├── item_detail.html        # Item detail view
│   ├── admin_dashboard.html    # Admin dashboard
│   ├── manage_pickups.html     # Manage pickups
│   ├── search_results.html     # Search results
│   └── static/
│       ├── css/style.css       # Custom CSS
│       └── js/main.js          # JavaScript functions
├── manage.py                   # Django management script
├── requirements.txt            # Python dependencies
├── db.sqlite3                  # SQLite database
└── README.md                   # Documentation

```

## Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Step-by-Step Installation

1. **Clone or extract the project**
   ```bash
   cd ewaste_management
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate virtual environment**
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Apply migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser (admin account)**
   ```bash
   python manage.py createsuperuser
   ```
   Follow the prompts to create an admin account.

7. **Load sample data (optional)**
   ```bash
   python manage.py loaddata initial_data
   ```

8. **Run the development server**
   ```bash
   python manage.py runserver
   ```

9. **Access the application**
   - Home Page: http://localhost:8000/
   - Admin Panel: http://localhost:8000/admin/

## Database Models

### EWasteCategory
Stores categories of e-waste items (Phones, Laptops, etc.)

### EWasteItem
Stores individual e-waste items reported by users

### PickupRequest
Tracks pickup requests for e-waste items

### RecyclingFacility
Information about recycling facilities

### Feedback
User feedback about the platform

## Usage

### For Regular Users
1. Sign up for an account
2. Log in to your dashboard
3. Click "Report E-Waste" to report items
4. Fill in the item details and preferred pickup date
5. Submit the form
6. Track your pickup status in the dashboard

### For Administrators
1. Log in with admin credentials
2. Access the Admin Dashboard at /admin-dashboard/
3. Manage pickups, facilities, and user accounts
4. View system statistics and reports

## Features Explained

### 1. Home Page
- Displays key statistics (items collected, active users, categories)
- Highlights main features of the platform
- Call-to-action buttons for new and existing users

### 2. About Page
- Explains the problem and solution
- Provides statistics about e-waste
- Lists core values of the platform

### 3. How It Works
- Step-by-step guide for the pickup process
- Visual representation of each step
- Benefits and features explanation

### 4. Facilities Page
- Lists all registered recycling facilities
- Shows contact information and operating hours
- Lists accepted items for each facility

### 5. Dashboard
- Personal statistics of reported items
- List of all reported items with status
- Quick links to report new items and view facilities

### 6. Report E-Waste
- Comprehensive form for reporting items
- Category and condition selection
- Location and contact information
- Preferred pickup date

## Security Features
- User authentication with Django's built-in system
- CSRF protection on all forms
- Password hashing
- Admin panel access control
- Session management

## Future Enhancements
- Email notifications for pickup status
- SMS reminders
- GPS tracking for pickups
- Impact statistics (materials recovered, CO2 saved)
- Mobile application
- Payment integration for premium services
- AI-based item classification
- Multi-language support

## Contributing
Feel free to fork and contribute to this project. Submit pull requests with improvements.

## License
This project is open source and available for educational purposes.

## Contact
For questions or support, contact: info@ewastehub.com

## Author
E-Waste Management System Team

---

**Happy Recycling! 🌱♻️**
