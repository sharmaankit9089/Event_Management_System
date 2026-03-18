# Eventify UI & OTP Implementation Guide

## ✅ Changes Made

### 1. **Modern Login & Registration UI**
   - **Files Updated:**
     - `templates/user/login.html` - Modern gradient-based login page
     - `templates/user/register.html` - Modern registration form with password strength indicator
   
   - **Features:**
     - Clean, modern design with gradient backgrounds
     - Email icon in input fields
     - Password visibility toggle (eye icon)
     - Smooth animations and hover effects
     - Responsive design for mobile devices
     - Better error/success messaging
     - Professional styling matching the FixerHub reference UI

### 2. **Email OTP Verification**
   - **New File:**
     - `templates/user/verify_otp.html` - OTP verification page
   
   - **Features:**
     - 6-digit OTP input fields
     - 10-minute countdown timer
     - Resend OTP functionality (60-second cooldown)
     - Auto-focus between input fields
     - Numeric input validation
     - Modern card-based design

### 3. **Backend Updates**
   - **Updated File:** `app.py`
   
   - **New Functions:**
     - `generate_otp()` - Generates random 6-digit OTP
     - `send_otp_email()` - Sends formatted HTML email with OTP
   
   - **New Routes:**
     - `/user/verify-otp` (GET/POST) - Handles OTP verification
   
   - **Modified Routes:**
     - `/user/register` - Now generates OTP instead of creating account immediately
     - `/user/login` - Fixed to use `check_password_hash()` for security
   
   - **Security Improvements:**
     - Passwords are now properly hashed with werkzeug
     - OTP has 10-minute expiration
     - Session-based flow for pending email verification

### 4. **Dependencies Added**
   - **Updated File:** `requirements.txt`
   
   - **New Packages:**
     - `Flask-Mail==0.9.1` - Email sending functionality
     - `pyotp==2.9.0` - OTP generation (for future enhancement)

### 5. **Configuration Updates**
   - **Updated File:** `.env`
   
   - **New Environment Variables:**
     ```
     MAIL_SERVER=smtp.gmail.com
     MAIL_PORT=587
     MAIL_USE_TLS=True
     MAIL_USERNAME=your_email@gmail.com
     MAIL_PASSWORD=your_app_password
     MAIL_DEFAULT_SENDER=noreply@eventify.com
     ```

## 🚀 Setup Instructions

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Configure Email (Gmail)

**Option A: Using Gmail App Password**
1. Go to [Google Account Security](https://myaccount.google.com/security)
2. Enable 2-Step Verification
3. Generate an "App Password" for Mail
4. Copy the 16-character password

**Option B: Using Other Email Providers**
- Gmail: Use app passwords (see above)
- Outlook: Use your email and password
- Custom SMTP: Update MAIL_SERVER and MAIL_PORT

### Step 3: Update .env File
```
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_16_char_app_password
MAIL_DEFAULT_SENDER=noreply@eventify.com
```

### Step 4: Run the Application
```bash
python app.py
```

## 📋 User Flow

### Registration Flow (NEW WITH OTP)
1. User enters name, email, password on `/user/register`
2. System generates 6-digit OTP and sends to email
3. User redirected to `/user/verify-otp`
4. User enters 6-digit OTP
5. Account created if OTP is valid
6. User redirected to login page

### Login Flow (IMPROVED)
1. User enters email and password on `/user/login`
2. System verifies password hash
3. Session created if credentials valid
4. User redirected to events page

## 🎨 UI/UX Features

### Login Page
- Gradient background (indigo to purple)
- Email field with envelope icon
- Password field with visibility toggle
- Secure login button with hover effects
- "Create one" link to registration
- Professional footer with "Secure login" message

### Registration Page
- Same modern gradient design
- Name field with user icon
- Email field with envelope icon
- Password strength indicator (colored bar)
- Confirm password field with checkmark icon
- "Continue to verify email" button
- Link to login page for existing users

### OTP Verification Page
- 6 separate input fields for OTP digits
- 10-minute countdown timer
- Resend OTP with 60-second cooldown
- Auto-focus between fields
- Success checkmark icon at top
- Email display showing where OTP was sent

## 🔒 Security Features

1. **Password Hashing** - Uses werkzeug.security with PBKDF2
2. **OTP Expiration** - 10-minute validity period
3. **Email Verification** - Prevents invalid email registrations
4. **Session Management** - Secure Flask sessions
5. **Environment Variables** - No hardcoded credentials

## 📧 Email Template

The OTP email includes:
- Professional HTML formatting
- Clear, readable OTP display
- Expiration time information
- Company branding
- Security footer

## ⚙️ Customization Options

### Change OTP Duration
In `app.py`, modify:
```python
exp_time = datetime.now() + timedelta(minutes=10)  # Change 10 to desired minutes
```

### Customize Email Template
In `app.py`, update the `send_otp_email()` function's HTML content

### Adjust Color Scheme
In template files, search for:
- `#6366f1` - Primary indigo color
- `#a855f7` - Secondary purple color
- Modify classes like `from-indigo-600`, `to-purple-600`

## 🐛 Troubleshooting

### Email Not Sending
1. Check MAIL_USERNAME and MAIL_PASSWORD in .env
2. Verify Gmail allows less secure apps (if using Gmail)
3. Check email server logs: `python app.py` and monitor console

### OTP Not Working
1. Verify MAIL_SERVER configuration
2. Check browser console for JavaScript errors
3. Ensure all 6 OTP digits are entered

### Login Issues
1. Ensure user completed OTP verification
2. Check password hash in database
3. Verify session secret key is set

## 📝 Database Requirements

Ensure your MySQL `users` table includes:
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🔄 Next Steps

1. **Test Email Configuration** - Verify OTP emails are sending
2. **Deploy to Production** - Update .env with production credentials
3. **Monitor Email Failed** - Log failed email sends
4. **Add Resend OTP Endpoint** - Implement server-side OTP resend
5. **Rate Limiting** - Add rate limiting to prevent brute force

## 📦 Files Modified Summary

| File | Changes |
|------|---------|
| `app.py` | Added OTP logic, email config, updated login/register routes |
| `templates/user/login.html` | Complete redesign with modern UI |
| `templates/user/register.html` | Modern UI with password strength indicator |
| `templates/user/verify_otp.html` | NEW - OTP verification page |
| `.env` | Added email configuration variables |
| `requirements.txt` | Added Flask-Mail and pyotp |

---

**Created:** March 19, 2026
**Status:** Ready for Testing
