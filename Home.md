<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <!-- Add your CSS stylesheets or external stylesheets here -->
</head>
<body>

  <h1>Welcome to the PathPioneer Wiki!</h1>

  <h2>Project Overview</h2>
  <p>PathPioneer is an interactive platform aimed at guiding GenZ IT interns through a structured learning path. It incorporates quizzes, skill assessments, and user authentication.</p>

  <h2>File Structure</h2>
  <pre>
    src/
        - components/
            - Footer.js
            - Fraction.css
            - Fraction.js
            - Navbar.js
            - RewardPunishment.js
            - SkillsMatrix.js
        - contexts/
            - auth.js
        - images/
            - logo.png
        - app.css
        - HomePage.js
        - index.js
        - LoginPage.js
        - ResetPassword.js
        - SignUpPage.js
    - config.js
  </pre>

  <!-- Repeat the same structure as below for each section (Components, Contexts, Pages, Configuration, Entry Point) -->

  <!-- Component Section -->
  <h2>Components</h2>

  <h3>Footer.js</h3>
  <p>Description: Renders the footer section.</p>
  <p>Functionality: Displays copyright information.</p>

  <!-- Include code snippet -->
  <pre><code class="language-js">
    import React from 'react';
    const Footer = () => {
    return (
             <footer className="footer footer-center p-4 text-base-content">
              <aside>
               <p>Copyright © 2023 - All right reserved by PathPioneer</p>
              </aside>
             </footer>
           );
         }; 
  </code></pre>

  <!-- Continue with the rest of the components... -->

  <!-- Context Section -->
  <h2>Contexts</h2>

  <h3>auth.js</h3>
  <p>Description: Handles user authentication functionality using Firebase.</p>
  <p>Functionality: Manages user signup, login, password reset, and logout functionalities.</p>

  <!-- Include code snippet -->
  <pre><code class="language-js">
    import React, { useState, useEffect, useContext, createContext } from 'react';
import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  sendPasswordResetEmail,
  signOut as firebaseSignOut,
} from 'firebase/auth';
import { auth } from '../../config';
import { useCookies } from 'react-cookie';


const AuthContext = createContext();

export const useAuth = () => {
  return useContext(AuthContext);
};

export const ContextProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [cookies, setCookie, removeCookie] = useCookies(['user']);

  useEffect(() => {
    const storedUser = cookies.user;
    if (storedUser) {
      setUser(storedUser);
    } else {
      const unsubscribe = auth.onAuthStateChanged((user) => {
        setUser(user);
      });

      return () => unsubscribe();
    }
  }, [cookies.user]);

  const signUpWithEmailAndPassword = async (email, password) => {
    try {
      const userCredential = await createUserWithEmailAndPassword(auth, email, password);
      setUser(userCredential.user);
      setCookie('user', userCredential.user, { path: '/' });
    } catch (error) {
      console.error('Error signing up with email and password', error);
    }
  };

  const signInWithEmail = async (email, password) => {
    try {
      const userCredential = await signInWithEmailAndPassword(auth, email, password);
      setUser(userCredential.user);
      setCookie('user', userCredential.user, { path: '/' });
    } catch (error) {
      console.error('Error signing in with email and password', error);
    }
  };

  const resetPassword = async (email) => {
    try {
      await sendPasswordResetEmail(auth, email);
    } catch (error) {
      console.error('Error sending password reset email', error);
      throw error; 
    }
  };
  
  const signOut = async () => {
    try {
      await firebaseSignOut(auth);
      removeCookie('user', { path: '/' });
    } catch (error) {
      console.error('Error signing out', error);
    }
  };

  const values = {
    user,
    signUpWithEmailAndPassword,
    signInWithEmail,
    resetPassword,
    signOut,
  };

  return <AuthContext.Provider value={values}>{children}</AuthContext.Provider>;
};  </code></pre>

  <!-- Continue with the rest of the contexts... -->

  <!-- Page Section -->
  <!-- Include code snippets and descriptions for pages like HomePage.js, LoginPage.js, etc. -->

  <!-- Configuration Section -->
  <!-- Include code snippets and descriptions for configuration files like config.js -->

  <!-- Entry Point Section -->
  <!-- Include code snippets and descriptions for entry point files like index.js -->

  <!-- External Dependencies Section -->
  <!-- List any external dependencies like React Router, Firebase, etc. -->

</body>
</html>
