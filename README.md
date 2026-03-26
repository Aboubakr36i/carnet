# MaxMoto - Motorcycle Service Management System

🏍️ **Professional motorcycle maintenance tracking platform with phone authentication**

## 🎯 Features

### Client Features
- ✅ **Phone Authentication (OTP)** - Secure login via SMS using Twilio Verify
- ✅ **Dashboard** - View personal info and motorcycle details with photo
- ✅ **Maintenance History** - Complete timeline of all services
- ✅ **PDF Reports** - Download professional maintenance reports
- ✅ **WhatsApp Integration** - Quick contact button
- ✅ **Next Maintenance Reminder** - Smart maintenance prediction
- ✅ **Multi-language** - French & Arabic support

### Admin Features
- ✅ **Secure Admin Panel** - Email/password authentication
- ✅ **Client Management** - Add/edit clients with motorcycle info
- ✅ **Photo Upload** - Upload motorcycle photos
- ✅ **Maintenance Tracking** - Add services with date, mileage, notes
- ✅ **Service Checklist** - Pre-defined services (Vidange, Filtres, Chaîne, etc.)
- ✅ **Complete History** - View all client maintenance records

## 🎨 Design

- **Theme**: Black & Red motorcycle aesthetic
- **Responsive**: Mobile-first design
- **Modern UI**: Card-based layout with backdrop blur effects
- **Professional**: Clean and simple UX

## 🚀 Setup Instructions

### 1. Twilio Configuration (Required for OTP)

To enable phone authentication, you need to set up Twilio Verify:

1. **Create Twilio Account**: Sign up at https://www.twilio.com
2. **Create Verify Service**:
   - Go to Console → Verify → Services
   - Click "Create new Service"
   - Name it "MaxMoto" and save
   - Copy the Service SID
3. **Get Credentials**:
   - Account SID: Found in Console Dashboard
   - Auth Token: Found in Console Dashboard (click to reveal)
   - Verify Service SID: From step 2

4. **Add Environment Variables**:
   You need to add these to your Supabase environment:
   - `TWILIO_ACCOUNT_SID`
   - `TWILIO_AUTH_TOKEN`
   - `TWILIO_VERIFY_SERVICE_SID`

**Note**: The app works in demo mode without Twilio. Any 6-digit code will be accepted for testing.

### 2. Admin Login

Default credentials:
- Email: `admin@maxmoto.ma`
- Password: `admin123`

## 📱 User Flow

### Client Journey
1. Enter phone number → Receive OTP via SMS
2. Enter 6-digit code → Login
3. View dashboard with motorcycle info & photo
4. Browse maintenance history
5. Download PDF report or contact via WhatsApp

### Admin Journey
1. Login with email/password
2. Add new clients with motorcycle details
3. Upload motorcycle photos
4. Add maintenance records with services
5. Track all client histories

## 🔧 Technical Stack

- **Frontend**: React + TypeScript
- **Routing**: React Router v7
- **UI Components**: Radix UI + Tailwind CSS
- **PDF Generation**: jsPDF + jsPDF-autotable
- **Backend**: Hono (Edge Function)
- **Database**: Supabase KV Store
- **SMS**: Twilio Verify API
- **Styling**: Tailwind CSS v4

## 🎯 API Endpoints

```
POST /make-server-e090d2f1/send-otp
POST /make-server-e090d2f1/verify-otp
GET  /make-server-e090d2f1/client/:phone
POST /make-server-e090d2f1/client
GET  /make-server-e090d2f1/clients
POST /make-server-e090d2f1/maintenance
```

## 📊 Services Tracked

- 🛢️ Vidange (Oil Change)
- 🔧 Filtre à huile (Oil Filter)
- 💨 Filtre à air (Air Filter)
- ⛓️ Chaîne (Chain)
- 🛑 Plaquettes de frein (Brake Pads)
- ⚡ Bougie (Spark Plug)

## 🌍 Multi-language Support

- **French** (Français) - Primary
- **Arabic** (العربية) - Secondary

Toggle language using the globe icon in the header.

## 📄 PDF Reports Include

- ✅ **MaxMoto Logo** - Professional branding at the top
- ✅ **Company Information** - Contact details (+212 778 791 161)
- ✅ **Client Information** - Name, phone, report date
- ✅ **Motorcycle Details** - Brand, model, license plate
- ✅ **Motorcycle Photo** - High-quality image with red border (if uploaded by admin)
- ✅ **Complete Maintenance History** - Professional table with:
  - Sequential numbering
  - Date of service
  - Mileage (formatted with thousands separator)
  - Services performed
  - Technical notes
- ✅ **Summary Section** - Total maintenance count and next service recommendation
- ✅ **Professional Formatting** - Red/black color scheme, rounded corners, borders
- ✅ **Timestamp** - Auto-generated date and time
- ✅ **Custom Filename** - `MaxMoto_Rapport_ClientName_2026-03-25.pdf`

### How to Use the Photo Feature:

**Admin Side:**
1. Login to admin panel
2. Click "Ajouter Client" (Add Client)
3. Fill in client and motorcycle details
4. Click "Upload Photo" and select motorcycle image
5. Preview appears instantly
6. Save client

**Client Side:**
1. Client logs in and sees their motorcycle photo on dashboard
2. Clicks "Télécharger PDF" button
3. PDF is generated with the motorcycle photo included
4. Photo appears centered with a red MaxMoto border

**Photo appears in:**
- ✅ Client Dashboard - Large display card
- ✅ Admin Client List - Thumbnail preview
- ✅ PDF Report - Professional presentation with border and caption

### How to Download PDF:

1. **Client View**: Click the red "Télécharger PDF" button on the dashboard
2. **Automatic Download**: PDF is generated instantly with all maintenance history
3. **Professional Quality**: Ready to print or share with insurance companies

## 💡 Next Steps / Enhancements

- [ ] SMS notifications when maintenance is added
- [ ] Loyalty points system
- [ ] Analytics dashboard for admin
- [ ] Maintenance reminder automation
- [ ] Multiple photo support per motorcycle
- [ ] Service cost tracking
- [ ] Invoice generation
- [ ] Client appointment booking

## ⚠️ Important Notes

1. **Demo Mode**: Without Twilio credentials, the app accepts any 6-digit code
2. **Security**: Admin credentials should be changed in production
3. **Storage**: Photos are currently base64 encoded (use Supabase Storage for production)
4. **WhatsApp**: Configured with +212 778 791 161

## 🏍️ Brand

**MaxMoto.ma** - Équipements et Accessoires Moto

Building customer trust and improving retention through professional service tracking.

---

© 2026 MaxMoto. All rights reserved.