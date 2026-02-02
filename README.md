# PropertyPro V1 Updated - Property Management System

A modern, comprehensive web-based property management system designed for small landlords and agencies in Kenya. **Updated with Tailwind CSS, sidebar navigation, and enhanced UI/UX.**

![Version](https://img.shields.io/badge/version-2.0-blue.svg)
![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)
![Tailwind](https://img.shields.io/badge/Tailwind-3.x-06B6D4.svg)

## 🎨 What's New in V2.0

### Visual Updates
- ✅ **Tailwind CSS** - Replaced Bootstrap with modern utility-first CSS
- ✅ **Sidebar Navigation** - Fixed left sidebar (256px) for better UX
- ✅ **Modern Color Scheme** - Teal (#006D77) primary with amber accents
- ✅ **Enhanced Typography** - Poppins display font + Inter body font
- ✅ **Mobile Responsive** - Hamburger menu with smooth animations

### Dashboard Improvements
- ✅ **Gradient Stat Cards** - Eye-catching cards with backdrop effects
- ✅ **Chart.js Integration** - Revenue trends and income distribution charts
- ✅ **Activity Feed** - Real-time activity with icons
- ✅ **Enhanced Tables** - Better hover states and responsive design
- ✅ **Professional Layout** - Grid-based responsive layouts

### User Experience
- ✅ **Smooth Animations** - Card hovers, transitions, and micro-interactions
- ✅ **Better Navigation** - Icon-based sidebar with clear active states
- ✅ **Flash Messages** - Beautiful alert system with auto-dismiss
- ✅ **Profile Dropdown** - Clean user menu at sidebar bottom

## 🚀 Features

### Core Functionality
- **Property & Unit Management** - Manage multiple properties and their units
- **Tenant Management** - Track tenant information, leases, and documents
- **Automated Billing** - Generate invoices with M-Pesa integration
- **Payment Tracking** - Record and reconcile rent payments with e-receipts
- **Maintenance Management** - Track maintenance requests with SLA monitoring
- **Reporting & Analytics** - Real-time dashboards and financial reports
- **Role-Based Access** - Separate interfaces for Managers, Owners, and Tenants

### Kenya-First Features
- M-Pesa PayBill/Till integration (ready for implementation)
- KES currency support
- SMS/Email notifications (ready for implementation)
- Mobile-responsive design

## 💻 Technology Stack

### Backend
- **Python 3.8+**
- **Flask 3.0** - Web framework
- **Jinja2** - Template engine

### Frontend
- **HTML5/CSS3** - Structure and styling
- **Tailwind CSS 3.x** - Utility-first CSS framework
- **Chart.js 4.4** - Data visualization
- **Google Fonts** - Poppins & Inter typography
- **Vanilla JavaScript** - Interactivity

## 📦 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Extract the ZIP
```bash
unzip PropertyPro_v1_Updated.zip
cd PropertyPro_v1_Updated
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Run the Application
```bash
# Using the startup script (recommended)
python run.py

# Or directly
python app.py
```

The application will start on `http://localhost:5000`

## 🔐 Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Property Manager | admin@propertypro.com | admin123 |
| Property Owner | owner@propertypro.com | owner123 |
| Tenant | tenant@propertypro.com | tenant123 |

## 📱 Screenshots

### Manager Dashboard
- 4 statistics cards with gradient backgrounds
- Properties overview table
- Recent activity feed with icons
- Recent payments and maintenance tables

### Owner Dashboard
- Financial overview cards
- Revenue trend line chart (Chart.js)
- Income distribution doughnut chart
- Property performance table
- Recent transactions

### Sidebar Navigation
- Fixed left sidebar (256px width)
- Icon-based navigation
- Role-specific menu items
- Profile dropdown at bottom
- Mobile hamburger menu

## 🎯 User Roles & Permissions

### Property Manager (Admin)
- Full access to all features
- Manage properties, units, and tenants
- Record payments and generate invoices
- Handle maintenance requests
- Generate reports and analytics
- System configuration

### Property Owner
- View property portfolio performance
- Monitor revenue and occupancy rates
- Access financial reports
- View maintenance requests
- Read-only access to most features

### Tenant
- View payment history
- Make rent payments via M-Pesa
- Submit maintenance requests
- Download receipts
- View lease information

## 📂 Project Structure

```
PropertyPro_v1_Updated/
├── app.py                      # Main Flask application
├── run.py                      # Startup script
├── requirements.txt            # Python dependencies
├── README.md                   # This file
├── CUSTOMIZATION_GUIDE.md      # Detailed customization guide
├── QUICK_REFERENCE.md          # Quick implementation reference
│
├── templates/                  # Jinja2 templates
│   ├── base.html              # Base template (with Tailwind & Sidebar)
│   ├── index.html             # Landing page
│   ├── login.html             # Login page
│   ├── register.html          # Registration page
│   ├── dashboard_manager.html # Manager dashboard
│   ├── dashboard_owner.html   # Owner dashboard
│   ├── dashboard_tenant.html  # Tenant dashboard
│   ├── properties.html        # Properties list
│   ├── units.html             # Units list
│   ├── tenants.html           # Tenants list
│   ├── payments.html          # Payments list
│   ├── maintenance.html       # Maintenance list
│   ├── maintenance_form.html  # Maintenance request form
│   ├── reports.html           # Reports page
│   ├── settings.html          # Settings page
│   └── profile.html           # User profile
│
└── static/                    # Static assets (to be created)
    ├── uploads/               # User uploads
    └── images/                # Images (if needed)
```

## 🎨 Color Scheme

### Primary Colors
- **Primary**: `#006D77` (Teal)
- **Primary Dark**: `#00565D`
- **Primary Light**: `#83C5BE`

### Secondary Colors
- **Secondary**: `#FFB703` (Amber)
- **Secondary Dark**: `#FB8500`

### Accent Colors
- **Success**: `#10b981` (Green)
- **Warning**: `#f59e0b` (Yellow)
- **Danger**: `#ef4444` (Red)
- **Info**: `#3b82f6` (Blue)

## 🔧 Customization

### Changing Colors
Edit the Tailwind configuration in `templates/base.html`:

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: {
                    DEFAULT: '#006D77',  // Change this
                    dark: '#00565D',
                    light: '#83C5BE'
                }
            }
        }
    }
}
```

### Adding Navigation Items
Add to the sidebar in `templates/base.html`:

```html
<a href="{{ url_for('your_route') }}" 
   class="flex items-center px-4 py-3 rounded-lg hover:bg-primary-dark">
    <svg class="w-5 h-5 mr-3"><!-- Icon --></svg>
    <span class="font-medium">Your Page</span>
</a>
```

### Modifying Stat Cards
Edit the gradient colors in dashboard templates:

```html
<div class="bg-gradient-to-br from-green-500 to-green-600">
    <!-- Change from-color and to-color -->
</div>
```

## 📊 Chart Configuration

Charts use Chart.js 4.4. Customize in dashboard templates:

```javascript
new Chart(ctx, {
    type: 'line',
    data: { /* your data */ },
    options: {
        plugins: {
            tooltip: {
                backgroundColor: '#1f2937',
                cornerRadius: 8
            }
        }
    }
});
```

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Mobile Responsiveness

### Breakpoints
- **Mobile**: < 768px (sidebar hidden, hamburger visible)
- **Tablet**: ≥ 768px (sidebar visible)
- **Desktop**: ≥ 1024px (full layout)

### Mobile Features
- Hamburger menu button
- Slide-in sidebar with backdrop
- Responsive grid layouts (1/2/4 columns)
- Touch-friendly buttons

## 🚧 To Be Implemented (Backend)

- ⏳ MySQL database integration
- ⏳ M-Pesa API integration
- ⏳ SMS/Email notifications
- ⏳ PDF receipt generation
- ⏳ CSV export functionality
- ⏳ Image upload processing
- ⏳ Authentication & authorization
- ⏳ Data validation & sanitization

## 🔒 Security Considerations

### Implemented
- Session management
- Role-based access control

### Recommended for Production
- Password hashing (bcrypt)
- CSRF protection
- HTTPS/SSL certificates
- Environment variables for secrets
- Database connection pooling
- Rate limiting
- Backup strategies
- Audit logging

## 🚀 Deployment

### Development
```bash
python run.py
```

### Production (Example with Gunicorn)
```bash
# Install Gunicorn
pip install gunicorn

# Run with Gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### Environment Variables (Production)
```bash
export FLASK_ENV=production
export SECRET_KEY=your-secret-key-here
export DATABASE_URL=your-database-url
```

## 📚 Documentation

- **CUSTOMIZATION_GUIDE.md** - Comprehensive customization documentation
- **QUICK_REFERENCE.md** - Quick implementation snippets
- Inline code comments
- Jinja2 template documentation

## 🎓 Learning Resources

### Tailwind CSS
- [Official Documentation](https://tailwindcss.com/docs)
- [Tailwind UI Components](https://tailwindui.com/)

### Chart.js
- [Official Documentation](https://www.chartjs.org/docs)
- [Chart.js Examples](https://www.chartjs.org/samples)

### Flask
- [Official Documentation](https://flask.palletsprojects.com/)
- [Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)

## 🤝 Contributing

This is an academic project developed by:
- **Name**: Matheka Kimeu
- **Reg No**: 22/04091
- **Course**: BSc. Information Communication Technology
- **Institution**: KCA University
- **Supervisor**: Ezekiel Kuria

## 📄 License

This project is developed for academic purposes.

## 🆘 Support

### Troubleshooting

**Issue**: Sidebar not showing on mobile
**Solution**: Check that hamburger button has `onclick="toggleMobileMenu()"`

**Issue**: Charts not rendering
**Solution**: Ensure Chart.js CDN is loaded before chart scripts

**Issue**: Colors not matching theme
**Solution**: Verify Tailwind config in `base.html` head section

**Issue**: Flask module not found
**Solution**: Install dependencies: `pip install -r requirements.txt`

### Getting Help
1. Check the CUSTOMIZATION_GUIDE.md
2. Review the QUICK_REFERENCE.md
3. Examine code comments
4. Check browser console for errors

## 🎉 Acknowledgments

- KCA University School of Technology
- Supervisor: Ezekiel Kuria
- Tailwind CSS team
- Flask community
- Chart.js developers

## 📝 Version History

### v2.0 (January 2026)
- ✅ Migrated from Bootstrap to Tailwind CSS
- ✅ Implemented sidebar navigation
- ✅ Added Chart.js visualizations
- ✅ Enhanced mobile responsiveness
- ✅ Updated color scheme (teal theme)
- ✅ Improved typography (Poppins + Inter)
- ✅ Added gradient stat cards
- ✅ Enhanced activity feed
- ✅ Improved table designs

### v1.0 (January 2026)
- ✅ Initial release with Bootstrap
- ✅ Role-based dashboards
- ✅ Property and payment management UI
- ✅ Maintenance request system
- ✅ Responsive design

## 🗺️ Roadmap

### Phase 1 (Completed)
- ✅ Frontend implementation
- ✅ Template structure
- ✅ Responsive design
- ✅ Modern UI with Tailwind

### Phase 2 (Next)
- Database integration
- Backend logic implementation
- Authentication system
- M-Pesa integration

### Phase 3 (Future)
- SMS/Email notifications
- Advanced reporting
- Mobile app
- API development

---

**Built with ❤️ for PropertyPro**

**Updated Version**: 2.0 | **Release Date**: January 2026
