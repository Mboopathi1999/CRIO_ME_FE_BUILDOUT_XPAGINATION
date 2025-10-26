# XPagination - Employee Data Pagination App

A React application for displaying employee data with pagination functionality.

## Features

- Fetches employee data from the GeekTrust API
- Displays data in a table format with Name, Email, and Role columns
- Pagination with 10 rows per page
- Previous/Next button navigation
- Page number display
- Error handling with alert messages

## Getting Started

### Prerequisites

- Node.js and npm installed

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
mboopathi1999-ME_FE_BUILDOUT_XPAGINATION/
├── public/
│   └── index.html
├── src/
│   ├── App.js          # Main component with pagination logic
│   ├── App.css         # Styling
│   └── index.js        # Entry point
├── assessment/         # Test files
│   └── cypress/        # Cypress tests
├── package.json
├── run_assessment.sh   # Assessment runner
└── README.md
```

## Technical Requirements

- **Framework**: React (no external UI libraries)
- **API Endpoint**: https://geektrust.s3-ap-southeast-1.amazonaws.com/adminui-problem/members.json
- **Rows per Page**: 10
- **HTML Elements**: `table` for data, `button` for navigation
- **Button Labels**: "Previous" and "Next"
- **Error Handling**: Alert message "failed to fetch data" on API failure

## Running Tests

Run the assessment script to verify the implementation:

```bash
chmod +x run_assessment.sh
./run_assessment.sh
```

## Features

- ✅ Table-based employee data display
- ✅ 10 rows per page pagination
- ✅ Previous/Next button navigation
- ✅ Current page number display
- ✅ Error handling with alert messages
- ✅ Responsive styling
- ✅ Loading state

## Deployment

To submit your deployment link:

1. Deploy your application to any hosting platform
2. Create a file named `submit.txt` in the project root
3. Add your deployed link (starting with https) to the file
4. Run the assessment script to verify
