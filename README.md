# StudyBuddy Frontend Documentation

## Overview
The StudyBuddy frontend is a React application designed to provide users with a seamless experience for managing their flashcards and processing payments. This application connects to a backend API for authentication, flashcard management, and payment processing.

## Project Structure
The frontend project is organized as follows:

- **src/**: Contains all the source code for the application.
  - **pages/**: Contains the main pages of the application.
    - `Login.tsx`: Login form and authentication logic.
    - `Register.tsx`: Registration form for new users.
    - `Flashcards.tsx`: Displays and manages user flashcards.
    - `Payment.tsx`: Handles payment processing.
    - `Home.tsx`: Landing page of the application.
  - **components/**: Reusable components used throughout the application.
    - `FlashcardList.tsx`: Displays a list of flashcards.
    - `FlashcardForm.tsx`: Component for creating and editing flashcards.
    - `PaymentForm.tsx`: Component for handling payment forms.
  - **routes/**: Defines the routing for the application.
    - `AppRoutes.tsx`: Main routing configuration.
  - **services/**: Contains API service functions.
    - `authService.ts`: Functions for authentication-related API calls.
    - `flashcardService.ts`: Functions for flashcard management API calls.
    - `paymentService.ts`: Functions for payment processing API calls.
  - **types/**: TypeScript interfaces for the application.
    - `index.ts`: Exports types used in the frontend application.
  - `App.tsx`: Main application component that sets up routing.

## Getting Started
To get started with the frontend application, follow these steps:

1. **Clone the repository**:
   ```
   git clone <repository-url>
   cd StudyBuddy/frontend
   ```

2. **Install dependencies**:
   ```
   npm install
   ```

3. **Run the application**:
   ```
   npm start
   ```

The application will be available at `http://localhost:3000`.

## Features
- User authentication (login and registration)
- Flashcard management (create, read, update, delete)
- Payment processing integration

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License
This project is licensed under the MIT License. See the LICENSE file for details.