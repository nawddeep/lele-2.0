# Face Recognition Attendance System - React Frontend

A modern, responsive React-based frontend for the Face Recognition Attendance System. Features real-time video feed, attendance tracking, and comprehensive analytics.

## Features

✨ **Key Features:**
- 📊 **Dashboard** - Real-time attendance statistics and analytics
- 📹 **Mark Attendance** - Live camera feed with blink detection
- 📋 **Records** - Comprehensive attendance tracking and export
- 🎨 **Modern UI** - Beautiful, responsive design
- 📱 **Mobile Friendly** - Works on all devices
- ⚙️ **Customizable Settings** - Adjust detection parameters

## Project Structure

```
frontend/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.js
│   │   └── Navbar.css
│   ├── pages/
│   │   ├── Dashboard.js
│   │   ├── Dashboard.css
│   │   ├── AttendanceMarking.js
│   │   ├── AttendanceMarking.css
│   │   ├── AttendanceList.js
│   │   └── AttendanceList.css
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Steps

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The application will open in your browser at `http://localhost:3000`

## Available Scripts

### `npm start`
Runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

### `npm build`
Builds the app for production to the `build` folder.

### `npm test`
Launches the test runner in interactive watch mode.

## Pages Overview

### 1. Dashboard
- Total student count
- Present/Absent statistics
- Daily attendance percentage
- Recently marked students
- Daily summary chart

### 2. Mark Attendance
- Live camera feed
- Real-time blink detection feedback
- Adjustable sensitivity settings
- Anti-spoofing configuration
- List of marked students

### 3. Attendance Records
- Searchable attendance logs
- Filter by date
- Sort by time, name, or date
- Export to CSV
- Attendance statistics

## Configuration

### Camera Settings
- **Similarity Threshold**: Adjust face recognition accuracy (0-100%)
- **Anti-Spoof Timeout**: Time before anti-spoof alert (1-10 seconds)
- **Blink Detection Sensitivity**: Fine-tune blink detection (1-20)
- **Frame Skip**: Process every nth frame for performance

## API Integration

To connect this frontend with your Python backend, update the API endpoints:

```javascript
// Example API call
const response = await fetch('http://localhost:5000/api/attendance', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(data)
});
```

## Backend Integration

This frontend is designed to work with the Python backend. Ensure your backend is running and providing the following endpoints:

- `GET /api/attendance` - Fetch attendance records
- `POST /api/attendance` - Mark new attendance
- `GET /api/stats` - Get statistics
- `GET /api/students` - Get student list

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Performance Tips

1. **Optimize Camera Feed**: Reduce frame rate for better performance
2. **Lazy Loading**: Components are optimized for fast loading
3. **Responsive Design**: Automatically adapts to screen size

## Troubleshooting

### Camera Not Working
- Check browser permissions for camera access
- Ensure camera is connected and not used by another app
- Try refreshing the page

### Attendance Not Marking
- Verify backend is running
- Check network connectivity
- Review browser console for errors

### Poor Face Detection
- Adjust similarity threshold in settings
- Improve lighting conditions
- Ensure face is clearly visible

## Customization

### Colors
Modify the main colors in `App.css`:
```css
/* Primary gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Fonts
Change font family in `index.css`:
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

## Dependencies

- **react**: UI framework
- **react-dom**: DOM rendering
- **axios**: HTTP client (for API calls)
- **date-fns**: Date utilities
- **chart.js**: Charts library (optional)

## Future Enhancements

- 📈 Advanced analytics and reports
- 🔐 User authentication and roles
- 📧 Email notifications
- 📱 Mobile app version
- 🎯 Multiple class/section support
- 📸 Bulk student import
- 🔍 Advanced filtering options

## License

This project is part of the Face Recognition Attendance System.

## Support

For issues or questions, please refer to the main project documentation.

---

**Last Updated**: November 21, 2025
# lele-2.0
