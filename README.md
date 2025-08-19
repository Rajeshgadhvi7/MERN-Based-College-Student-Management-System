# College Student Management System

A comprehensive web-based Student Management System built with the MERN stack.

## Technology Stack

- **Frontend:** React.js with Tailwind CSS
- **Backend:** Node.js with Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT (JSON Web Tokens)

## Features

### Student Portal
- Student registration & profile management
- Academic records & transcript access
- Course enrollment & schedule viewing
- Assignment submission & grade tracking
- Fee payment & financial records
- Attendance tracking

### Faculty Portal
- Course management & curriculum planning
- Student grade entry & assessment
- Attendance recording
- Assignment creation & evaluation
- Student progress monitoring

### Administrative Panel
- Student admission & registration
- Faculty management
- Course & department management
- Fee structure & payment tracking
- Report generation & analytics
- System configuration

## Project Structure

```
college-sms/
├── client/                 # React.js frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── utils/
│   └── package.json
├── server/                 # Node.js backend
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── config/
└── README.md
```

## Installation & Setup

### Backend Setup
```bash
cd server
npm install
npm run dev
```

### Frontend Setup
```bash
cd client
npm install
npm start
```

## Environment Variables

Create `.env` files in both client and server directories with the required environment variables.

## API Documentation

The API follows RESTful conventions with the following main endpoints:
- `/api/auth` - Authentication routes
- `/api/students` - Student management
- `/api/faculty` - Faculty operations
- `/api/admin` - Administrative functions
- `/api/courses` - Course management

## License

This project is licensed under the MIT License.
