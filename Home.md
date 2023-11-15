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
    .fraction {
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  
  .numerator {
    font-size: 24px; /* Set your desired font size */
  }
  
  .denominator {
    font-size: 24px; /* Set your desired font size */
  }
  </code></pre>


  <pre><code class="language-js">
    import React from 'react';
import './fraction.css'; // Import your CSS file

const Fraction = ({ x, y }) => {
  return (
    <div className="fraction">
      <div className="numerator">{x}</div>
      <div className="denominator">{y}</div>
    </div>
  );
};

export default Fraction;
  </code></pre>


  <pre><code class="language-js">
    import React, { useEffect } from 'react';
import { useAuth } from '../contexts/auth';
import '../app.css';

import logo1 from '../images/logo1.png';

import {BsFillPersonFill} from 'react-icons/bs';
import { Link } from 'react-router-dom/dist';

const Navbar = () => {
  const { user, signOut } = useAuth();

  const handleLogout = async (e) => {
    e.preventDefault();
    try {
      await signOut();
    } catch (error) {
      console.error('Error signing in:', error);
      
    }
  };
  return (
    <div className="navbar bg-base-100">
        <div className="flex-1">
            <label tabIndex={0} className="btn btn-ghost btn-circle avatar ml-5 inline-block">
            <div className=" w-12  rounded-full">
                <img src={logo1} />
            </div>
            
            </label>
            <a href='/' className="btn btn-ghost normal-case text-xl"><span className=" text-indigo-500 text-2xl logo">Path</span><span className=" text-fuchsia-500 text-2xl logo">Pioneer</span></a>
        </div>
    <div className="flex-none mr-2">
        <div className="dropdown dropdown-end">
        <label tabIndex={0} className="btn btn-ghost btn-circle avatar">
            <div className="w-10 rounded-full">
                {
                    !user ? <BsFillPersonFill className=' w-10 h-8 bg-primary text-white' /> :
                    <BsFillPersonFill className=' w-10 h-8 bg-secondary text-white' />
                }
            </div>
        </label>
        <ul tabIndex={0} className="menu menu-sm dropdown-content mt-3 z-[1] p-2 shadow bg-base-100 rounded-box w-52">
            <li className=' mb-2'>
            {
                !user ? (
                    <a className="justify-between text-xs bg-primary text-white">
                {
                    user?.email ? user.email : "Sign In to Elevate"
                }
            </a>
                ) :
                (
                    <a className="justify-between text-xs bg-secondary text-white">
                {
                    user?.email ? user.email : "Your Profile"
                }
            </a>
                )
            }
            </li>
            {
            user ? (
                <li>
                    <Link onClick={handleLogout}>Logout</Link>
                </li>
                ) : (
                <>
                <li className=' mb-2'>
                    <Link to={'/login'} >Login</Link>
                </li>
                <li>
                    <Link to={'/register'} >Register</Link>
                </li>
                </>
                )
            }
        </ul>
        </div>
    </div>
    </div>
  );
};

export default Navbar;
  </code></pre>

  <pre><code class="language-js">
    import React from "react";

const SkillsMatrix = ({ userAnswers, questions }) => {
  const calculateSkills = () => {
    const skills = {};

    // Iterate through user answers and update corresponding skills based on topic and focus area
    for (const [questionIndex, userAnswer] of Object.entries(userAnswers)) {
      const question = questions[questionIndex];
      const { topic, focus_area } = question;

      // Initialize skills for the topic if not already initialized
      if (!skills[topic]) {
        skills[topic] = {};
      }

      // Initialize skills for the focus area if not already initialized
      if (!skills[topic][focus_area]) {
        skills[topic][focus_area] = 0;
      }

      // Increment skill value for the corresponding topic and focus area
      if (userAnswer === question.correct_answer) {
        skills[topic][focus_area]++;
      }
    }

    return skills;
  };

  const skills = calculateSkills();

  return (
    <div className="skills-matrix">
      <h2>Skills Matrix</h2>
      {Object.keys(skills).map((topic) => (
        <div key={topic}>
          <h3>{topic}</h3>
          {Object.keys(skills[topic]).map((focusArea) => (
            <div key={focusArea} className="progress-container">
              <label>{focusArea}</label>
              <progress
                className={`progress ${skills[topic][focusArea] > 1 ? "progress-success" : "progress-error"}`}
                value={skills[topic][focusArea]}
                max="100"
              ></progress>
            </div>
          ))}
        </div>
      ))}
    </div>
  );
};

export default SkillsMatrix;
  </code></pre>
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
