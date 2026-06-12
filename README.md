# Online Voting System with OTP Verification

A full-stack online voting system built with React, TypeScript, and Supabase featuring OTP verification for secure authentication.

## Features

### User Features
- **User Registration**: Register with name, email, and phone number
- **OTP Authentication**: Login using phone number with 6-digit OTP verification
- **OTP Expiration**: OTPs expire after 2 minutes for enhanced security
- **View Elections**: Browse all active elections
- **Cast Votes**: Vote for candidates in elections
- **Vote Once**: Each user can only vote once per election
- **Vote Confirmation**: Receive confirmation after successful vote submission

### Admin Features
- **Admin Login**: Secure admin authentication (username: admin, password: admin123)
- **Manage Elections**: Create, edit, and delete elections
- **Manage Candidates**: Add, edit, and delete candidates for each election
- **View Results**: Real-time vote counts and percentages for each election
- **Winner Display**: Automatically highlights the leading candidate

## Technology Stack

### Frontend
- React 18
- TypeScript
- Tailwind CSS
- Lucide React (icons)
- Vite (build tool)

### Backend
- Supabase (database & authentication)
- Supabase Edge Functions (serverless API)
- PostgreSQL (database)

## Database Schema

### Tables
- **users**: User registration data
- **elections**: Election information
- **candidates**: Candidate information for each election
- **votes**: Vote records (with unique constraint per user per election)
- **otps**: OTP codes with expiration
- **admins**: Admin credentials

## API Endpoints (Edge Functions)

### User Authentication
- `generate-otp`: Generate and send OTP to phone number
- `verify-otp`: Verify OTP code and authenticate user
- `register-user`: Register new user account

### Elections & Voting
- `get-elections`: Get all active elections
- `get-election-details`: Get election details with candidates
- `cast-vote`: Submit vote for a candidate

### Admin Operations
- `admin-login`: Admin authentication
- `admin-manage-elections`: CRUD operations for elections
- `admin-manage-candidates`: CRUD operations for candidates
- `admin-get-results`: Get voting results for an election

## Getting Started

### Prerequisites
- Node.js 18+
- Supabase account

### Installation

1. Install dependencies:
```bash
npm install
```

2. The Supabase environment variables are already configured in `.env`

3. Start the development server:
```bash
npm run dev
```

4. Build for production:
```bash
npm run build
```

## Usage

### For Voters

1. **Register**:
   - Click "Don't have an account? Register"
   - Enter your name, email, and phone number
   - Click "Register"

2. **Login**:
   - Enter your phone number
   - Click "Send OTP"
   - An OTP will be displayed in an alert (for demo purposes)
   - Enter the 6-digit OTP
   - Click "Verify OTP"

3. **Vote**:
   - Browse active elections on the dashboard
   - Click "Vote Now" on an election
   - Select your preferred candidate
   - Click "Submit Vote"
   - View confirmation message

### For Admins

1. **Login**:
   - Click "Admin Login" button
   - Username: `admin`
   - Password: `admin123`

2. **Manage Elections**:
   - Click "New Election" to create an election
   - Edit or delete existing elections
   - Toggle election active status

3. **Manage Candidates**:
   - Select an election
   - Click "Add Candidate" to add a candidate
   - Edit or delete existing candidates

4. **View Results**:
   - Click "View Results"
   - Select an election
   - View real-time vote counts and percentages
   - Winner is highlighted with a yellow border

## Security Features

- OTP expiration after 2 minutes
- One vote per user per election (enforced at database level)
- Row Level Security (RLS) policies on all tables
- Input validation on all forms
- Secure API endpoints

## Sample Data

The system comes with sample elections:
- Presidential Election 2024 (3 candidates)
- Student Council President (2 candidates)

## Project Structure

```
src/
├── components/          # React components
│   ├── Login.tsx       # User login with OTP
│   ├── Register.tsx    # User registration
│   ├── Dashboard.tsx   # User dashboard
│   ├── VotingPage.tsx  # Voting interface
│   ├── AdminLogin.tsx  # Admin login
│   └── AdminPanel.tsx  # Admin management panel
├── types/              # TypeScript type definitions
├── utils/              # Utility functions
│   └── api.ts         # API client
├── App.tsx            # Main app component with routing
└── main.tsx           # App entry point

supabase/
└── functions/          # Edge Functions
    ├── generate-otp/
    ├── verify-otp/
    ├── register-user/
    ├── get-elections/
    ├── get-election-details/
    ├── cast-vote/
    ├── admin-login/
    ├── admin-manage-elections/
    ├── admin-manage-candidates/
    └── admin-get-results/
```

## Future Enhancements

- SMS integration for actual OTP delivery
- Email notifications
- Multi-factor authentication
- Real-time vote count updates using websockets
- Export results to PDF/CSV
- Voter verification with ID documents
- Blockchain-based vote recording
- Mobile app version

## License

MIT License
