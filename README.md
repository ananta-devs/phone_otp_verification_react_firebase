# Phone OTP Verification with React and Firebase

This project implements a secure and efficient phone number OTP (One-Time Password) verification system using React for the frontend and Firebase for backend authentication.

## Features

*   **Phone Number Authentication**: Users can sign in or sign up using their phone numbers.
*   **OTP Verification**: Secure OTP generation and verification powered by Firebase Authentication.
*   **React Frontend**: A responsive and intuitive user interface built with React.
*   **Firebase Integration**: Seamless integration with Firebase services for authentication and potentially other backend functionalities.

## Technologies Used

*   **React**: A JavaScript library for building user interfaces.
*   **Firebase**: A platform developed by Google for creating mobile and web applications. Specifically, Firebase Authentication is used for phone OTP.
*   **Tailwind CSS**: A utility-first CSS framework for rapidly building custom designs.

## Installation

To get a local copy up and running, follow these steps:

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/ananta-devs/phone_otp_verification_react_firebase.git
    cd phone_otp_verification_react_firebase
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    # or yarn install
    ```

3.  **Set up Firebase**: 
    *   Create a new Firebase project in the [Firebase Console](https://console.firebase.google.com/).
    *   Enable Phone number authentication in the Firebase Authentication section.
    *   Add your web app to the Firebase project and copy your Firebase configuration.
    *   Create a `.env` file in the root of the project and add your Firebase configuration variables. For example:
        ```
        REACT_APP_FIREBASE_API_KEY=YOUR_API_KEY
        REACT_APP_FIREBASE_AUTH_DOMAIN=YOUR_AUTH_DOMAIN
        REACT_APP_FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
        REACT_APP_FIREBASE_STORAGE_BUCKET=YOUR_STORAGE_BUCKET
        REACT_APP_FIREBASE_MESSAGING_SENDER_ID=YOUR_MESSAGING_SENDER_ID
        REACT_APP_FIREBASE_APP_ID=YOUR_APP_ID
        ```

## Usage

To run the application in development mode:

```bash
npm start
# or yarn start
```

Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.
You will also see any lint errors in the console.

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information. (Note: A `LICENSE` file is not included in this project. You may want to create one.)

## Contact

Your Name/Organization - [Your Email/Website]

Project Link: [https://github.com/ananta-devs/phone_otp_verification_react_firebase](https://github.com/ananta-devs/phone_otp_verification_react_firebase)