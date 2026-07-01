# Smart Attendance System

A comprehensive Flutter + Supabase mobile application for automated attendance tracking using QR codes, designed to prevent cheating and streamline the attendance process.

## Overview

The Smart Attendance System is a role-based application that allows lecturers to generate time-limited QR codes for attendance sessions and students to mark their attendance by scanning these QR codes. The system includes anti-cheating measures, real-time monitoring, and comprehensive reporting capabilities.

## Features

### Lecturer Features
- **Class Management**: Create and manage classes with unique codes
- **QR Code Generation**: Generate short-lived QR codes (15-20 seconds) for attendance sessions
- **Live Attendance Monitoring**: Real-time view of students marking attendance
- **Attendance Reports**: Download comprehensive Excel reports with attendance statistics
- **Session Management**: Start and end attendance sessions with full control
- **Analytics Dashboard**: View attendance statistics and trends

### Student Features
- **Class Enrollment**: Join classes using class codes
- **QR Scanning**: Scan QR codes to mark attendance
- **Attendance History**: View personal attendance records
- **Class Details**: See attendance status for each class session
- **Device Tracking**: Automatic device identification for security

## Technology Stack

- **Frontend**: Flutter (latest stable)
- **Backend**: Supabase (PostgreSQL, Auth, Realtime)
- **State Management**: Provider
- **QR Code**: qr_flutter (generation), mobile_scanner (scanning)
- **Reports**: Excel package
- **Device Info**: device_info_plus

## Project Structure

```
lib/
├── core/
│   ├── constants/          # App constants and configuration
│   ├── theme/              # Theme and styling
│   └── utils/              # Utility functions
├── data/
│   ├── models/             # Data models
│   ├── repositories/       # Data repositories
│   └── services/           # Business logic services
├── logic/
│   └── providers/          # State management providers
└── ui/
    ├── screens/            # App screens
    │   ├── auth/           # Authentication screens
    │   ├── lecturer/       # Lecturer-specific screens
    │   └── student/        # Student-specific screens
    └── widgets/            # Reusable widgets
```

## Database Schema

### Tables

1. **profiles**
   - User information with role-based access
   - Fields: id, full_name, role, matric_number, department, created_at

2. **classes**
   - Class information managed by lecturers
   - Fields: id, code, title, lecturer_id, created_at

3. **enrollments**
   - Student enrollments in classes
   - Fields: id, class_id, student_id, created_at

4. **attendance_sessions**
   - QR code sessions with expiry timestamps
   - Fields: id, class_id, lecturer_id, session_code, qr_data, starts_at, expires_at, is_active, created_at

5. **attendance_records**
   - Individual attendance records with MAC address tracking
   - Fields: id, session_id, student_id, mac_address, scanned_at

## Security Features

### Anti-Cheating Measures
1. **QR Code Expiry**: QR codes expire between 15-20 seconds after generation
2. **MAC Address Tracking**: Only one scan per device per session
3. **Session Validation**: Attendance can only be marked during active sessions
4. **Enrollment Verification**: Students must be enrolled to mark attendance
5. **Duplicate Prevention**: One student can only mark attendance once per session
6. **Row Level Security (RLS)**: Database-level access control

### Authentication
- Email/password authentication via Supabase Auth
- Role-based access control (Lecturer/Student)
- Session persistence
- Secure logout

## Installation & Setup

### Prerequisites
- Flutter SDK (latest stable)
- Dart SDK
- Supabase account and project

### Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd smart_attendance/app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Supabase**
   - Update `lib/core/constants/supabase_constants.dart` with your Supabase URL and anonymous key
   - Create the database schema using the migration file in `supabase/migrations/`

4. **Run the application**
   ```bash
   flutter run
   ```

## Usage Guide

### For Lecturers

1. **Create a Class**
   - Navigate to "My Classes"
   - Tap the "+" button
   - Enter class code and title
   - Tap "Create Class"

2. **Start Attendance Session**
   - Select a class from the list
   - Adjust QR code expiry time (15-20 seconds)
   - Tap "Generate QR Code"
   - Display the QR code to students

3. **Monitor Attendance**
   - View live attendance updates as students scan
   - See student names and scan times
   - Tap "End Session" when done

4. **Download Reports**
   - Tap the download icon in class details
   - Select "Download Excel Report"
   - Report includes attendance statistics and analysis

### For Students

1. **Enroll in a Class**
   - Navigate to "My Classes"
   - Tap the "+" button
   - Enter the class code provided by lecturer
   - Tap "Enroll"

2. **Mark Attendance**
   - Select an enrolled class
   - Tap the menu (three dots)
   - Select "Scan Attendance"
   - Point camera at the QR code
   - Attendance is automatically recorded

3. **View Attendance History**
   - Navigate to "History" tab
   - View all attendance records
   - See dates, times, and device information

## API Endpoints & Services

### AuthService
- `signUp()` - Register new user
- `signIn()` - Authenticate user
- `signOut()` - Logout user
- `getCurrentUserProfile()` - Fetch current user profile

### ClassService
- `createClass()` - Create new class
- `getClassesByLecturer()` - Fetch lecturer's classes
- `updateClass()` - Update class details
- `deleteClass()` - Delete class

### AttendanceService
- `createSession()` - Create attendance session with QR
- `getActiveSession()` - Get current active session
- `recordAttendance()` - Mark student attendance
- `getSessionAttendance()` - Fetch session records
- `getClassStatistics()` - Calculate attendance stats

### EnrollmentService
- `enrollStudent()` - Enroll student in class
- `getStudentEnrolledClasses()` - Fetch student's classes
- `isStudentEnrolled()` - Check enrollment status

### ReportService
- `generateClassReport()` - Generate Excel class report
- `generateSessionReport()` - Generate session-specific report

### ValidationService
- `validateQRCode()` - Comprehensive QR validation
- `validateEmail()` - Email format validation
- `validatePassword()` - Password strength validation

## Error Handling

The application includes comprehensive error handling for:
- Network failures
- Authentication errors
- Validation errors
- Session expiry
- Duplicate scans
- Device conflicts
- Database errors

All errors are displayed with user-friendly messages.

## Performance Optimizations

1. **Caching**: Student and class data are cached locally
2. **Lazy Loading**: Attendance records loaded on demand
3. **Efficient Queries**: Optimized database queries with proper indexing
4. **Realtime Updates**: Live attendance monitoring without polling
5. **Image Optimization**: QR codes generated efficiently

## Testing

### Unit Tests
```bash
flutter test
```

### Integration Tests
```bash
flutter test integration_test/
```

## Troubleshooting

### Common Issues

1. **QR Code Not Scanning**
   - Ensure camera permissions are granted
   - Check lighting conditions
   - Verify QR code hasn't expired

2. **Attendance Not Recording**
   - Verify internet connection
   - Check if you're enrolled in the class
   - Ensure session is still active

3. **Login Issues**
   - Verify email and password
   - Check if account exists
   - Reset password if forgotten

## Future Enhancements

- [ ] Biometric authentication
- [ ] Offline mode with sync
- [ ] Advanced analytics dashboard
- [ ] Attendance predictions
- [ ] Multi-language support
- [ ] Dark mode improvements
- [ ] Batch enrollment
- [ ] Attendance notifications

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.

## Support

For issues, questions, or suggestions, please contact the development team or create an issue in the repository.

## Changelog

### Version 1.0.0 (June 2026)
- Initial release
- Lecturer features: Class management, QR generation, attendance monitoring
- Student features: Class enrollment, QR scanning, attendance history
- Comprehensive reporting and analytics
- Anti-cheating measures with MAC address tracking
- Real-time attendance updates

---

**Last Updated**: June 25, 2026

