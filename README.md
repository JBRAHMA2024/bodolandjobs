# Brahma Info Portal (bodolandjobs.com)

Brahma Info Portal is a dynamic job listing platform designed to connect job seekers with the latest opportunities in the Bodoland region and beyond. It serves as a one-stop source for government jobs, private sector vacancies, exam results, admit cards, and educational admissions.

## Features

### Public Interface
- **Job Search & Filtering**: Users can search for specific jobs or filter listings by categories (Government, Private, IT, Banking, Medical).
- **Dynamic Job Details**: A detailed view for every job post containing eligibility criteria, age limits, important dates, and official links.
- **Responsive Design**: A mobile-friendly interface built with custom CSS and Tailwind CSS.
- **Informational Pages**: Dedicated sections for About Us, Admissions, and Results.

### Admin Dashboard
- **Secure Authentication**: Login system for administrators using Firebase Auth.
- **Content Management**: Full Create, Read, Update, and Delete (CRUD) capabilities for job posts.
- **Rich Text Editing**: Admin interface includes editors for formatting job descriptions, qualifications, and other details.
- **Preview Mode**: Admins can preview how a job post will look before publishing it live.

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6 Modules)
- **Styling**: Custom CSS (`homepage.css`) and Tailwind CSS (via CDN).
- **Backend**: Firebase Firestore (Database) & Firebase Authentication.
- **Icons**: Bootstrap Icons.

## Setup and Installation

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd BRAHMA-INFO-PORTAL
   ```

2. **Firebase Configuration**
   This project relies on Firebase. You must provide your own Firebase configuration keys.
   
   Create a file named `config.js` inside the `scripts/` folder:
   
   ```javascript
   // scripts/config.js
   const firebaseConfig = {
       apiKey: "YOUR_API_KEY",
       authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
       projectId: "YOUR_PROJECT_ID",
       storageBucket: "YOUR_PROJECT_ID.appspot.com",
       messagingSenderId: "YOUR_SENDER_ID",
       appId: "YOUR_APP_ID"
   };

   export { firebaseConfig };
   ```

3. **Running the Project**
   Since the project uses JavaScript ES6 modules (`type="module"`), you cannot simply open the HTML files directly in a browser due to CORS policies. You must use a local development server.

   - **VS Code**: Install the "Live Server" extension, right-click `homepage.html`, and select "Open with Live Server".
   - **Python**: Run `python -m http.server` in the project root.
   - **Node**: Run `npx http-server` in the project root.

## Project Structure

- `homepage.html`: The main landing page displaying the job grid.
- `job-template.html`: The template used to render individual job details dynamically.
- `admin-page.html`: The protected dashboard for managing job posts.
- `scripts/`: Contains the application logic (`homepage.js`, `admin.js`, `job-template.js`, etc.).
