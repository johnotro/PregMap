# PregMap - Maternal Health Management Platform

> **Transforming Maternal Health in Kenya through Digital Innovation**

PregMap is a comprehensive maternal health management platform designed to improve antenatal care (ANC) outcomes for expectant mothers in Kenya. The platform combines AI-driven health monitoring, community support, and healthcare provider integration to create a complete digital ecosystem for maternal health.

## 🌟 Overview

PregMap addresses critical gaps in maternal healthcare by providing:

- **AI-Powered Health Monitoring** - Predictive risk scoring and personalized health alerts
- **WHO-Aligned ANC Tracking** - Complete 8-visit antenatal care management
- **Community Support Network** - Peer-to-peer support and CHV integration
- **Healthcare Provider Portal** - Digital MCH booklet and clinical decision support
- **Multi-Channel Communication** - SMS, WhatsApp, and in-app notifications
- **Offline-First Design** - Works in low-connectivity rural areas

## 🚀 Key Features

### For Expectant Mothers
- **Smart ANC Reminders** - AI-driven scheduling with SMS/WhatsApp notifications
- **Health Risk Assessment** - Early detection of potential complications
- **Community Support** - Connect with other mothers in your area
- **AI Health Assistant** - 24/7 medically-trained chatbot for pregnancy questions
- **Digital Health Records** - Complete pregnancy tracking and history
- **Multi-Language Support** - Swahili and English interface

### For Healthcare Providers
- **Digital MCH Booklet** - Complete patient registration and management
- **Clinical Decision Support** - AI-powered risk analytics and recommendations
- **Missed Visit Tracking** - Automated follow-up and escalation
- **Population Health Analytics** - Hospital-level insights and reporting
- **Integration Ready** - DHIS2 and OpenMRS compatibility

### For Community Health Volunteers
- **Patient Management** - Track mothers in your care
- **Group Communications** - Send bulk reminders and updates
- **Clinic Coordination** - Seamless referral and follow-up
- **Training Resources** - Access to educational materials

## 🏗️ Technical Architecture

### Frontend Stack
- **React 18** with TypeScript for type-safe development
- **Vite** for fast development and optimized builds
- **Tailwind CSS** for responsive, mobile-first design
- **Radix UI** components for accessible, professional interface
- **React Router** for client-side navigation
- **React Query** for efficient data fetching and caching

### Backend Stack
- **Node.js** with Express.js for robust API development
- **TypeScript** for type-safe backend development
- **PostgreSQL** with AWS RDS for scalable database storage
- **Prisma ORM** for type-safe database operations
- **JWT Authentication** with refresh token support
- **Rate Limiting** and comprehensive security middleware
- **Email Integration** for notifications and verification

### Key Dependencies
- **UI Components**: Comprehensive component library with Radix UI primitives
- **Forms**: React Hook Form with Zod validation
- **Charts**: Recharts for health data visualization
- **Date Handling**: date-fns for date manipulation
- **Icons**: Lucide React for consistent iconography

### Project Structure
```
src/
├── components/          # Reusable UI components
│   ├── ui/             # Base UI component library
│   ├── HeroSection.tsx # Landing page hero
│   ├── FeaturesSection.tsx # Feature showcase
│   └── ...
├── pages/              # Application pages/routes
│   ├── Index.tsx       # Landing page
│   ├── MotherDashboard.tsx # Mother's health dashboard
│   ├── HospitalDashboard.tsx # Healthcare provider portal
│   └── ...
├── assets/             # Images and static resources
├── hooks/              # Custom React hooks
└── lib/                # Utility functions
```

## 📱 Application Routes

### Public Pages
- `/` - Landing page with features and information
- `/problem` - Problem statement and solution overview
- `/how-it-works` - User journey and process explanation
- `/features` - Detailed feature showcase
- `/stories` - Success stories and testimonials
- `/partners` - Partner organizations and integrations
- `/team` - Team information and profiles
- `/contact` - Contact information and support

### Healthcare Provider Portal
- `/hospital-auth` - Hospital authentication and login
- `/hospital-dashboard` - Main provider dashboard
- `/hospital-admin` - Administrative functions
- `/mother-registration` - New patient registration

### Mother Health Portal
- `/mother-dashboard/:motherId` - Personal health dashboard
- `/mother-tracking` - Mother tracking overview
- `/mother-tracking/:motherId` - Detailed mother tracking
- `/anc-visits/:motherId` - ANC visit management
- `/present-pregnancy/:motherId` - Current pregnancy tracking
- `/weight-monitoring/:motherId` - Weight tracking charts
- `/preventive-services/:motherId` - Preventive care management
- `/malaria-prophylaxis/:motherId` - Malaria prevention tracking
- `/maternal-serology/:motherId` - Blood test management
- `/pmtct-interventions/:motherId` - HIV prevention care
- `/iron-folic-acid/:motherId` - Supplementation tracking

## 🛠️ Development Setup

### Prerequisites
- Node.js 18+ 
- PostgreSQL database (AWS RDS recommended)
- npm or yarn package manager
- Git for version control

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/ILUNGAMULALA/PregMap-Version1.git
   cd PregMap-Version1
   ```

2. **Setup Backend (Windows)**
   ```bash
   setup-backend.bat
   ```

3. **Setup Backend (Linux/Mac)**
   ```bash
   chmod +x setup-backend.sh
   ./setup-backend.sh
   ```

4. **Install Frontend Dependencies**
   ```bash
   npm install
   ```

5. **Start Development Servers**
   ```bash
   # Terminal 1 - Backend API
   cd backend
   npm run dev
   
   # Terminal 2 - Frontend
   npm run dev
   ```

6. **Access the Application**
   - Frontend: `http://localhost:5173`
   - Backend API: `http://localhost:5000`
   - API Health Check: `http://localhost:5000/health`

### Manual Setup

If you prefer manual setup:

#### Backend Setup
```bash
cd backend
npm install
cp env.example .env
# Update .env with your database and email configuration
npx prisma generate
npx prisma migrate dev
node scripts/setup-db.js
npm run dev
```

#### Frontend Setup
```bash
npm install
npm run dev
```

### Available Scripts

#### Frontend
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run build:dev` - Build in development mode
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint for code quality

#### Backend
- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint
- `npm run migrate` - Run database migrations
- `npm run generate` - Generate Prisma client
- `npm run studio` - Open Prisma Studio

## 🔌 Backend API

The PregMap backend provides a comprehensive REST API with the following features:

### Authentication & Security
- JWT-based authentication with refresh tokens
- Role-based access control (Hospital Admin, Doctor, Nurse, etc.)
- Rate limiting and input validation
- Password hashing with bcrypt
- Email verification and password reset

### Core Endpoints
- **Authentication**: Hospital and user registration/login
- **Hospital Management**: Complete hospital profile management
- **User Management**: Healthcare staff management
- **Patient Management**: Patient registration and tracking
- **Visit Management**: ANC visits and appointments
- **Records Management**: Medical records and documentation

### Database Schema
- **Hospitals**: Hospital information and registration
- **Users**: Healthcare staff with role-based permissions
- **Patients**: Patient records and medical information
- **Visits**: Patient visits and appointments
- **PatientRecords**: Medical records, lab results, prescriptions

### Sample API Usage
```typescript
// Hospital Registration
const response = await apiClient.hospitalRegister({
  hospitalName: "Kenyatta National Hospital",
  hospitalType: "general",
  adminEmail: "admin@knh.ac.ke",
  // ... other fields
});

// User Login
const loginResponse = await apiClient.userLogin(
  "doctor@knh.ac.ke", 
  "password123"
);
```

For detailed API documentation, see [Backend README](backend/README.md).

## 📊 Health Tracking Modules

### ANC Visit Management
- WHO-aligned 8-visit schedule
- Visit history and upcoming appointments
- Clinical notes and observations
- Risk assessment and alerts

### Weight Monitoring
- Interactive weight tracking charts
- Gestational weight gain guidelines
- Trend analysis and alerts
- BMI calculations

### Preventive Services
- Immunization tracking
- Vitamin supplementation
- Health education materials
- Follow-up scheduling

### Maternal Serology
- Blood test result management
- HIV, Hepatitis B, Syphilis screening
- Repeat testing schedules
- Result interpretation and counseling

### PMTCT Interventions
- HIV prevention of mother-to-child transmission
- ARV medication tracking
- Infant feeding counseling
- Partner testing coordination

## 🔒 Security & Privacy

- **Data Encryption** - All sensitive data encrypted at rest and in transit
- **Access Control** - Role-based permissions for different user types
- **Audit Logging** - Complete audit trail of all system activities
- **Compliance** - Adherence to Kenya Data Protection Act and WHO standards
- **Privacy Protection** - Patient data anonymization for analytics

## 🌍 Localization

- **Multi-language Support** - Swahili and English interfaces
- **Cultural Adaptation** - Content tailored for Kenyan healthcare context
- **Accessibility** - Designed for users with varying technical literacy
- **Offline Capability** - Functions without internet connectivity

## 🤝 Contributing

We welcome contributions to improve PregMap! Please see our contributing guidelines for:

- Code style and standards
- Pull request process
- Issue reporting
- Feature requests

## 📄 Documentation

- [Mother Registration Requirements](MOTHER_REGISTRATION_REQUIREMENTS.md) - Detailed registration process documentation
- [Doctor's Portal Documentation](PREGMAP_DOCTORS_PORTAL_DOCUMENTATION.md) - Healthcare provider system documentation

## 🏥 Integration Capabilities

- **DHIS2** - National health information system integration
- **OpenMRS** - Open source medical record system
- **SMS/WhatsApp** - Multi-channel communication via Africa's Talking
- **Laboratory Systems** - HL7 FHIR standard integration
- **Hospital Management** - EMR and HIS system connectivity

## 📈 Impact & Metrics

- **1000+** Mothers supported
- **8** WHO-aligned ANC visits tracked
- **24/7** AI health assistant availability
- **Multi-channel** reminder delivery (SMS, WhatsApp, in-app)

## 🚀 Future Roadmap

- **Wearable Integration** - Blood pressure and glucose monitoring
- **Teleconsultation** - Video consultation capabilities
- **Advanced Analytics** - Population health insights
- **Mobile Apps** - Native iOS and Android applications
- **AI Enhancements** - Advanced predictive modeling

## 📞 Support & Contact

For support, questions, or partnership inquiries:

- **Email**: support@pregmap.ke
- **Phone**: +254 XXX XXX XXX
- **Website**: [pregmap.ke](https://pregmap.ke)

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**PregMap** - *Mapping Better Maternal Journeys* 🗺️❤️

*Empowering Kenyan mothers with technology-driven maternal healthcare solutions.*#   P r e g M a p  
 #   P r e g M a p  
 