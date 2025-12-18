# Projet Académique de Développement Web

This repository contains a web application developed as part of an academic project. The primary goal of this project is to build an interactive and responsive web application using modern web development frameworks and technologies.

---

## Project Goal

The main objective of this project is to gain hands-on experience in web development by creating a functional and user-friendly application. The project focuses on using **React** as the main framework along with **HTML**, **CSS**, and **JavaScript** for building the interface, and incorporates additional tools and technologies to enhance functionality.

---

## Technologies Used

### Core Technologies:
- **React.js**: For building the dynamic user interface.
- **JavaScript (ES6+)**: For implementing functionality and interactivity.
- **HTML5**: To structure the web application.
- **CSS3**: For styling and responsive design.

### Additional Tools:
- **TypeScript**: Used for type safety in parts of the application.
- **Node.js & npm**: For managing dependencies and local development server.
- **Other Libraries/Tools**:
  - Additional libraries can be listed here as needed (e.g., Axios, React Router, etc.).

---

## Project Features

- **Responsive Design**: Mobile-first interface built for both small and large screen sizes.
- **Dynamic Components**: Interactive UI built with reusable React components.
- **State Management**: Using React's state and hooks for dynamic updates.
- **Extra Functionality**: Integration of technologies like TypeScript for enhanced developer experience.

---

## Requirements

Before running the project, ensure you have the following installed:

1. **Node.js** (v14 or higher) and npm (Node Package Manager):
   - [Download and install Node.js](https://nodejs.org/)
   - Verify installation:
     ```sh
     node -v
     npm -v
     ```

2. **Code Editor** (optional, but recommended):
   - [Visual Studio Code](https://code.visualstudio.com/)

---

## Setup Instructions

To set up and run the project locally, follow the steps below:

1. **Clone the Repository**:
   ```sh
   git clone https://github.com/ZERayane/Projet-acad-mique-de-d-veloppement-web.git
   cd Projet-acad-mique-de-d-veloppement-web
   ```

2. **Install Dependencies**:
   Install all required project dependencies using npm:
   ```sh
   npm install
   ```

3. **Start the Development Server**:
   Run the app in the development mode:
   ```sh
   npm run dev
   ```

4. **Access the Application**:
   - Once the above command is executed, a local URL (e.g., `http://localhost:3000`) will be displayed in the terminal.
   - Open this URL in your browser to view the application.

---

## Troubleshooting

If the application doesn't work as expected, try the following:

1. **Resolve Port Conflicts**:
   If port `3000` is in use by another application, specify a different port:
   ```sh
   PORT=3001 npm run dev
   ```

2. **Browser Console Logs**:
   Check browser developer tools for JavaScript errors or warnings.

3. **Reinstall Dependencies**:
   If errors occur during installation:
   ```sh
   rm -rf node_modules package-lock.json
   npm install
   ```
