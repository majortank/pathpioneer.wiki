# Welcome to the PathPioneer Wiki! 🌟
## Project Overview 🚀
PathPioneer is an interactive platform designed to guide GenZ IT interns through a structured learning path. It incorporates quizzes, skill assessments, and user authentication.

## API pathioneerapi [https://www.pioneerapi.tangikuu.tech/](https://www.pioneerapi.tangikuu.tech/)
## File Structure 📁

```
src/
├── components/
|   ├── Footer.js               // Component for the footer section
|   ├── Fraction.css            // CSS file for styling Fraction component
|   ├── Fraction.js             // Component for handling fractions
|   ├── Navbar.js               // Component for navigation bar
|   ├── RewardPunishment.js     // Component related to rewards and punishments
|   └── SkillsMatrix.js         // Component for managing skills matrix
|
├── contexts/
|   └── auth.js                 // Context for authentication-related logic
|
├── images/
|   └── logo.png                // Image file (likely a project logo)
|
├── app.css                     // Global CSS styles for the app
├── app.js                      // Main file where the app is initialized
├── HomePage.js                 // Component representing the home page
├── index.html                  // HTML entry point for the app
├── index.js                    // JavaScript entry point for rendering the app
├── LoginPage.js                // Component for the login page
├── ResetPassword.js            // Component for password reset functionality
├── SignUpPage.js               // Component for user sign-up
└── config.js                   // Configuration file (possibly containing app settings)

```

# src/Components/ 🧩
Contains reusable UI components used across the application. Each component usually has its folder containing the component file (e.g., Component.js), any associated style files (e.g., Component.css), and possibly test files.


### JavaScript Snipped (Footer.js)
> This Footer component encapsulates the HTML structure and content for the footer of a webpage, including a copyright notice. It's designed to be reusable across multiple pages or components within a React application.

- `import React from 'react';`: Imports the React module, necessary for using JSX and creating React components.
- `Footer = () => { ... };`: Defines a functional component named Footer.
- `return ( ... );`: The component's JSX markup. It renders a `<footer>` element with specific classes applied for styling purposes using Tailwind CSS.
- `className="footer footer-center p-4 text-base-content"`: Applies Tailwind CSS classes to the `<footer>` element for styling. Classes like `footer`, `footer-center`, `p-4`, and `text-base-content` are used for positioning, padding, and text styling.
- `...`: Contains the copyright notice within a `<p>` element.
- `Copyright © 2023 - All rights reserved by PathPioneer`: Displays the copyright notice with the year and the company name.
- `export default Footer;`: Exports the Footer component so that it can be imported and used in other parts of the application.

This Footer component encapsulates the HTML structure and content for the footer of a webpage, including a copyright notice. It's designed to be reusable across multiple pages or components within a React application.

```javascript
# Footer.js

// Footer.js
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

export default Footer
```

### JavaScript Snippet (Fraction.js)
> This component is designed to display fractions in a visually styled manner based on the values passed in as props (x as the numerator and y as the denominator), using the styles defined in the associated CSS file. Adjust the usage of this Fraction component by passing appropriate numerator and denominator values when using it in other parts of your React application.

- `import React from 'react';`: Imports the React module, necessary for creating React components.

- `import './fraction.css';`: Imports the associated CSS file fraction.css, allowing the component to apply the defined styles to its elements.

- `const Fraction = ({ x, y }) => { ... };`: Defines a functional component named Fraction that receives `x` and `y` as props.

- `...`: Wraps the numerator and denominator within a parent with the class name `fraction`, applying the CSS styles defined in the imported fraction.css file.

- `{x}`: Renders the numerator (`x`) within a `<span>` element with the class name `numerator`.

- `{y}`: Renders the denominator (`y`) within a `<span>` element with the class name `denominator`.

- `export default Fraction;`: Exports the Fraction component so that it can be imported and used in other parts of the application.


```javascript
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
```

### CSS Snippet (Fraction.css)
> The provided CSS code styles a component or class named .fraction. It sets up styles for displaying fractions in a column-oriented layout and defines specific styles for the numerator and denominator.

- `.fraction`: Defines styles for elements with the class name `fraction`.
    - `display: flex;`: Changes the display to a flex container, allowing flexible layouts.
    - `flex-direction: column;`: Sets the flex container to display its items vertically in a column layout.
    - `align-items: center;`: Aligns the flex container's items (numerator and denominator) along the cross-axis (vertically) at the center.
    
- `.numerator` and `.denominator`: Define styles for elements with the classes `numerator` and `denominator` respectively.
    - `font-size: 24px;`: Sets the font size to 24 pixels for both the numerator and denominator. This value can be adjusted to change the size of the text.


```css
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
```


### JavaScript Snippet (Navbar.js)

> This component handles the UI layout for a navigation bar and includes conditional rendering based on user authentication status to display different options and information accordingly. It integrates with authentication-related functionality from the useAuth context.

#### Imports

- `React` and `useEffect` from React.
- `useAuth` from a custom context (`auth.js`) used for authentication logic.
- `'../app.css'`: Imports a CSS file, likely containing global styles for the app.
- `logo1` from `'../images/logo1.png'`: Imports an image resource, probably a logo.
- `BsFillPersonFill` from `react-icons/bs`: Imports an icon component representing a person icon.
- `Link` from `'react-router-dom/dist'`: Imports the Link component from React Router DOM for navigation.

#### Navbar component

- Defines a functional component named `Navbar`.
- `useAuth()`: Utilizes the `useAuth` hook to access authentication-related functionalities like `user` (the authenticated user object) and `signOut` (a function to sign out the user).
- `handleLogout()`: Defines a function to handle user logout, preventing the default behavior of an event (likely a click) and calling the `signOut` function obtained from `useAuth()`.
- `return()`: Returns JSX that represents the structure and content of the Navbar.
- The JSX defines a navigation bar (`<div className="navbar bg-base-100">`) with sections for the logo, app name, user profile dropdown, and authentication links like login and register.
- Conditional rendering is used based on the `user` object to display different content and functionality for authenticated and unauthenticated users.
- `export default Navbar;`: Exports the Navbar component to make it available for use in other parts of the application.

```javascript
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
```

### JavaScript Snippet (RewardPunishment.js)
> This component is designed to provide visual feedback (either a thumbs-up or thumbs-down emoji) based on the correctness of a certain action or input (isCorrect prop). It then hides the message after 3 seconds using state and effects in React. Adjustments to timing, emojis, or styling can be made as per the application's requirements.

#### Imports
- Imports `React`, `useEffect`, and `useState` from the React library.

#### RewardPunishment Component:
- Receives a prop named `isCorrect`.
- Uses the `useState` hook to manage the visible state, initialized as true.

#### useEffect:
- Sets up a `setTimeout` within the effect that triggers after the component mounts.
- After 3 seconds (3000 milliseconds), it sets the visible state to false, effectively hiding the emoji message.

#### return Statement:
- Conditionally renders content based on the visible state.
- If `visible` is true, it renders either a success emoji (👍) or an error emoji (👎) based on the `isCorrect` prop.
- The emoji is wrapped in a `<span>` element with additional styling classes (`text-success` or `text-error`) for color and animation effects (`animate-ping`).

#### export default RewardPunishment;:
- Exports the `RewardPunishment` component for use in other parts of the application.

```javascript
import React, {useEffect, useState} from 'react';

const RewardPunishment = ({ isCorrect }) => {
  const [visible, setVisible] = useState(true);

  useEffect(() => {
    const timeout = setTimeout(() => {
      setVisible(false);
    }, 3000); // Hide the emoji after 3 seconds (3000 milliseconds)

    return () => clearTimeout(timeout); // Clean up the timeout on component unmount or re-render
  }, []); // Empty dependency array ensures the effect runs only once after the initial render

  return visible ? (
    <>
      {isCorrect ? (
        <>
          <div className="indicator-item indicator-middle indicator-center text-4xl">
            <span className='animate-ping flex flex-row-reverse text-success'>👍 Nooice!</span>
          </div>
        </>
      ) : (
        <>
          <div className="indicator-item indicator-middle indicator-center text-4xl">
            <span className='animate-ping flex flex-row-reverse text-error'>👎 Oops!</span>
          </div>
        </>
      )}
    </>
  ) : null;
};

export default RewardPunishment;

```

### JavaScript Snippet (SkillsMatrix.js)
> This component calculates and visualizes a skills matrix, organizing skills based on topics and focus areas provided in the questions prop and the correctness of answers stored in the userAnswers prop. The progress bars indicate skill levels for each focus area within different topics. Adjustments to the rendering or logic can be made according to the specific requirements of the application.

#### Import Statement:
Imports the `React` module from the `react` package.

##### SkillsMatrix Component:
- Accepts two props: `userAnswers` (an object containing user answers) and `questions` (an array of question objects).

##### calculateSkills Function:
- Calculates the skills matrix based on the provided `userAnswers` and `questions`.
- Initializes an empty `skills` object to store skills related to topics and focus areas.
- Iterates through `userAnswers` and updates the `skills` object based on the correctness of the answers for each topic and focus area.
- For each user answer, it extracts the `topic` and `focus_area` from the corresponding question and updates the `skills` object accordingly.

#### `const skills = calculateSkills();`:
- Calls the `calculateSkills` function to compute the skills matrix.

#### return() Statement:
- Renders JSX that represents the skills matrix structure.
- Generates a `<div>` with the class name `skills-matrix`.
- For each `topic` in the `skills` object, it creates a subsection with a heading (`<h3>`).
- For each `focusArea` within a topic, it displays a progress bar (`<progress>`) representing skill levels.
- The progress bar's value is determined by the number of correct answers for the specific `focusArea`, with its maximum value set to 100.
- The progress bar's color class (`progress-success` or `progress-error`) is determined based on the skill value being greater than 1.

#### `export default SkillsMatrix;`:
- Exports the `SkillsMatrix` component for use in other parts of the application.

```javascript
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
```
## src/Contexts/ 🔄
If your application uses context API for state management, this folder holds the context providers, custom hooks, or other context-related files.
### JavaScript Snippet (auth.js)

> This code sets up a context for authentication, manages user authentication state, and provides functions for user registration, login, password reset, and logout throughout the React application.

## Imports:
- `React`, `useState`, `useEffect`, `useContext`, `createContext`: Imports necessary modules/hooks from React for state management and context creation.
- Firebase Auth Functions:
  - `getAuth`, `createUserWithEmailAndPassword`, `signInWithEmailAndPassword`, `sendPasswordResetEmail`, `signOut`: Imported functions from Firebase Auth to handle authentication operations.
- `auth` from `../../config`: Imports Firebase auth object from a configuration file (e.g., `config.js`) containing Firebase configuration settings.
- `useCookies`: Imports a hook (`useCookies`) from a package (`react-cookie`) used for managing cookies in React.

## Context Setup:
- `AuthContext`: Creates a React context using `createContext()` to manage authentication-related state and functions.
- `useAuth` Hook: Defines a custom hook `useAuth` that allows components to consume the authentication context.
- `ContextProvider` Component: Defines a component responsible for providing authentication-related state and functions to its children using the context.

## State and Effects:
- State Variables: Declares state variables (`user` and `cookies`) using the `useState` hook.
- `useEffect`: Sets up an effect to manage user authentication state:
  - Checks for a stored user in cookies. If found, sets the `user` state. If not found, subscribes to Firebase's `onAuthStateChanged` to listen for changes in user authentication state.

## Authentication Functions:
- `signUpWithEmailAndPassword`: Handles user registration using email and password. Upon success, updates the `user` state and sets a cookie with the user's information.
- `signInWithEmail`: Handles user login using email and password. On successful login, updates the `user` state and sets a cookie with the user's information.
- `resetPassword`: Handles sending a password reset email using the provided email address.
- `signOut`: Handles user logout. Removes the user cookie upon successful logout.

## Context Values and Provider:
- `values`: Contains authentication-related state and functions to be passed as values to the context.
- `AuthContext.Provider`: Provides the values to the context, making them available to its children components.

## Return:
- `return <AuthContext.Provider value={values}>{children}</AuthContext.Provider>;`: Renders the `AuthContext.Provider` component, wrapping the children components with access to the authentication context.

```javascript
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
};
```
## src/images/ 🖼️
Contains static assets like images, fonts, or other media files used within the application.
### Logo (logo.png)
`Add your logo in this folder`

## src/
Holds higher-level components representing individual pages or views in your application. Each page might have its folder containing the page component, its styles, and other related assets.
### global styles file (app.css) - Contains global styles, theme files, or CSS utilities used throughout the application.
> The code includes Tailwind CSS directives for base, components, and utilities.
> It sets up general styling for the body and applies custom styles to specific classes for various elements like flex containers, text, buttons, animation effects, and fraction styling (numerator and denominator parts).
> There's also a commented-out section that was an attempt to apply a red border to all elements for testing.

#### Tailwind CSS Configuration:
- `@tailwind base;`, `@tailwind components;`, `@tailwind utilities;`: Directives used by Tailwind CSS to inject its base styles, components, and utility classes into the CSS file.

#### General Body Styling:
- `body { ... }`: Styles applied to the `<body>` element.
  - Resets margin, padding, and box-sizing for consistent layout across browsers.
  - Sets the background color, font family, and default text color.
  - Defines minimum width and height of the viewport (100vw and 100vh respectively).
  - Handles overflow behavior for both vertical and horizontal scrolling.

#### Commented Out Code:
- `/* ... */`: A commented-out section that seems to be an attempt to apply a red border to all elements (`*`). This section is currently disabled.

#### Custom Styling:
- `.flex { ... }`: Styles applied to elements with the class `flex`.
  - Sets up a flex container with column direction and centered alignment.
  - Makes the container's height cover the full viewport height (100vh).
- `.logo { ... }`: Custom styles for elements with the class `logo`.
  - Overrides the font family for elements with this class to use the 'Acme' font.
- `.text { ... }`: Styling for elements with the class `text`.
  - Sets the font size to 16px for elements with this class.
- `.btn-outline { ... }`: Styling for buttons or elements with the class `btn-outline`.
  - Defines an outline color for these elements (#c026d3).
- `.animate-ping { ... }`: Styling for elements with the class `animate-ping`.
  - Applies an animation (ping) with specified timing to create a ping effect. The animation lasts 4s and is applied infinitely.
- `.numerator { ... }`, `.denominator { ... }`: Styling for elements with classes `numerator` and `denominator` respectively.
  - Sets borders for a fraction representation, giving styling to the numerator and denominator parts of the fraction.

```css
@tailwind base;
@tailwind components;
@tailwind utilities;


body {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    background-color: #f5f3ff;
    font-family: 'Roboto', sans-serif;
    color: #4b5563;
    min-width: 100vw;
    min-height: 100vh;
    overflow-y: auto;
    overflow-x: hidden;
}

/* * {
    border: solid red 1px;
} */

.flex {
    display: flex;
    flex-direction: column;
    align-items: center;
    height: 100vh; /* Set the container to fill the viewport height */
}

.logo {
    font-family: 'Acme', sans-serif !important;
}
  
.text {
font-size: 16px;
/* other styles */
}

.btn-outline {
    outline-color: #c026d3;
}

.animate-ping {
    animation: ping 4s cubic-bezier(0, 0, 0.2, 1) infinite;
}

.numerator {
    border-bottom: solid 1px #d946ef;
    border-bottom-left-radius: 0px;
    border-bottom-right-radius: 0px;
}

.denominator {
    border-top: solid 1px #d946ef;
    border-top-right-radius: 0px;
    border-top-left-radius: 0px;
}
```

### The root component (app.js) - routing setup file where the application's main structure or routing logic resides.
> This code sets up a basic routing structure for a React application using React Router.
> It imports necessary components and sets them to render based on specific URL paths.
> The Router, Route, Routes components from React Router are used to define the application's routing logic, rendering different components for different URLs.

#### Imports:
- `React`: Imports the React library.
- `'./app.css'`: Imports a CSS file for styling purposes.
- `{ HashRouter as Router, Route, Routes }`: Imports components (`HashRouter`, `Route`, `Routes`) from React Router for handling routing within the application.
- Component Imports: Imports components (`Navbar`, `HomePage`, `LoginPage`, `SignUpPage`) that correspond to different routes.

#### App Component:
- `const App = () => { ... }`: Defines the main functional component for the application.

#### Return:

#### Router Setup:
- **Uses HashRouter** (from React Router) as the top-level router component.

#### Components Rendering:
- `<Navbar />`: Renders the Navbar component at the top level. This component may represent a navigation bar that persists across different routes.

#### Routes Configuration:
- `<Routes>`: Wraps the individual `<Route>` components.
  - `<Route path="/" element={<HomePage />} />`: Sets up a route for the path `'/'` that renders the `HomePage` component when the URL matches this route.
  - `<Route path="/login" element={<LoginPage />} />`: Sets up a route for the path `'/login'` that renders the `LoginPage` component when the URL matches this route.
  - `<Route path="/register" element={<SignUpPage />} />`: Sets up a route for the path `'/register'` that renders the `SignUpPage` component when the URL matches this route.

#### Export:
- `export default App;`: Exports the `App` component to be used as the main entry point of the application.

```javascript
import React from 'react';
import './app.css';
import { HashRouter as Router, Route, Routes } from 'react-router-dom';
import Navbar from './components/navbar';
import HomePage from './HomePage';
import LoginPage from './LoginPage';
import SignUpPage from './SignUpPage';

const App = () => {
  return (
    <Router>
      <Navbar />
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/register" element={<SignUpPage />} />
      </Routes>
    </Router>
  );
};

export default App;
```

### The home page (HomePage.js) - the root directory according to routing above( Has the Assessment quiz)
> This component represents the main page of an assessment application. It fetches and displays questions based on the selected level, tracks user answers, calculates scores, handles navigation between questions, and provides a user-friendly interface for taking an assessment. It also handles authentication by redirecting users to the login page if not logged in.

#### Imports:
- `React`: Imports the React library.
- `'./app.css'`: Imports a CSS file for styling purposes.
- Component Imports: Imports various components (`SkillsMatrix`, `Footer`, `RewardPunishment`) used within the `HomePage` component.
- `useAuth` from `'./contexts/auth'`: Imports the `useAuth` hook from an authentication context.

#### HomePage Component:
- **Functional Component**: The `HomePage` component is a functional component.

#### State Variables:
- `questions`: Stores an array of questions fetched from an API.
- `currentQuestionIndex`: Keeps track of the index of the current question being displayed.
- `userAnswers`: Stores the user's answers to each question.
- `disabledOptions`: Tracks disabled options for each question.
- `selectedLevel`: Keeps track of the selected level (Beginner, Intermediate, Advanced).
- `user`: Holds the user authentication data obtained from the `useAuth` hook.

#### Hooks:
- `useNavigate` Hook: Initializes the `navigate` function from React Router for navigation.
- `useEffect` Hooks:
  - Checks if there's no user logged in and redirects to the login page using `navigate('/login')`.
  - Fetches questions based on the selected level when the component mounts or when `selectedLevel` changes.

#### Helper Functions:
- `shuffleArray`: Randomly shuffles an array.
- `calculateScore`: Computes the user's score based on correct answers.

#### Event Handling Functions:
- `handleLevelChange`: Handles the change in the selected level.
- `handleAnswerChange`: Handles changes in the user's selected answer for a question.
- `handleNextQuestion`, `handlePreviousQuestion`: Handle navigation to the next and previous questions respectively.

#### Rendering Logic:
- Conditional rendering based on the availability of questions.
- Displays a loading message if questions are being fetched.
- Displays UI elements related to displaying questions, level selection, progress, answers, navigation buttons, etc.
- Conditionally renders the `RewardPunishment` component based on whether an answer has been selected for the current question.

#### Return Statement:
- **Returns JSX elements** representing the UI of the `HomePage`.

#### Export:
- `export default HomePage;`: Exports the `HomePage` component for use in other parts of the application.


```javascript
import { redirect, useNavigate } from 'react-router-dom'; 
import React, { useState, useEffect } from "react";
import './app.css';
import SkillsMatrix from "./components/SkillsMatrix";
import Footer from "./components/Footer";
import RewardPunishment from "./components/RewardPunishment";

const API_BASE_URL = "https://www.pioneerapi.tangikuu.tech/question/all/";
// const API_BASE_URL = "http://localhost:8000/question/all/";


import logo from './images/logo.png';
import logo1 from './images/logo1.png';

import { useAuth } from './contexts/auth';

const HomePage = () => {
  const [questions, setQuestions] = useState([]);
  const [currentQuestionIndex, setCurrentQuestionIndex] = useState(0);
  const [userAnswers, setUserAnswers] = useState({});
  const [disabledOptions, setDisabledOptions] = useState({});
  const [selectedLevel, setSelectedLevel] = useState("Beginner");
  const { user, signOut } = useAuth();
    const navigate = useNavigate();
  useEffect(() => {
    if (!user){
        navigate('/login');
      }

  }, [user])
  
  const shuffleArray = (array) => {
    for (let i = array.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [array[i], array[j]] = [array[j], array[i]];
    }
    return array;
  };

  const fetchQuestions = (level) => {
    fetch(`${API_BASE_URL}${level}`)
      .then((response) => response.json())
      .then((data) => {
        const questionsWithShuffledOptions = data.map((question) => {
          const shuffledOptions = shuffleArray(question.options);
          return { ...question, options: shuffledOptions };
        });
        setQuestions(questionsWithShuffledOptions);
      })
      .catch((error) => console.error("Error fetching data: ", error));
  };
  

  useEffect(() => {
    fetchQuestions(selectedLevel);
  }, [selectedLevel]);

  const handleLevelChange = (event) => {
    setSelectedLevel(event.target.value);
  };

  const handleAnswerChange = (selectedAnswer) => {
    setUserAnswers({ ...userAnswers, [currentQuestionIndex]: selectedAnswer });
    setDisabledOptions({ ...disabledOptions, [currentQuestionIndex]: true });
  };

  const handleNextQuestion = () => {
    setCurrentQuestionIndex((prevIndex) => prevIndex + 1);
  };

  const handlePreviousQuestion = () => {
    setCurrentQuestionIndex((prevIndex) => prevIndex - 1);
  };

  const calculateScore = () => {
    return questions.reduce((score, question, index) => {
      const userAnswer = userAnswers[index];
      if (userAnswer === question.correct_answer) {
        score++;
      }
      return score;
    }, 0);
  };

  const currentQuestion = questions[currentQuestionIndex];

  if (!currentQuestion) {
    return <div>Loading...</div>;
  }

  const score = calculateScore();

  const isLastQuestion = currentQuestionIndex === questions.length - 1;

  const progress = Math.round(((currentQuestionIndex + 1) / questions.length) * 100);
  
  

  return (
    <>
      <div className="flex flex-col items-center">
        <div className="flex flex-col items-center">
        <div className="level-selector mt-5 w-full" style={{ display: "flex", justifyContent: "space-between", alignItems: "start", flexDirection:"column-reverse" }}>
          <div className=" ml-2">
            <label className="mr-3 ml-2 text-lg text-secondary">Select your level:</label>
            <select
              className="select select-secondary w-full max-w-xs"
              value={selectedLevel}
              onChange={handleLevelChange}
            >
              <option value="Beginner">Beginner</option>
              <option value="Intermediate">Intermediate</option>
              <option value="Advanced">Advanced</option>
            </select>
          </div>
          <div className="radial-progress bg-secondary text-secondary-content text-lg border-4 border-secondary ml-2 mb-4" style={{ "--value": progress, "--size": "3rem" }}>
            {progress}%
          </div>
        </div>

        <div className="indicator mt-10 max-w-7xl">
          <div className="indicator-item indicator-bottom indicator-center">
            <button className="numerator btn btn-secondary w-10 text-3xl"><span className=" mx-2">{score}</span></button>
            <button className="denominator btn btn-secondary w-10 text-3xl"><span className=" mx-2">{questions.length}</span></button>
          </div>
          {userAnswers[currentQuestionIndex] && ( // Display RewardPunishment component only if an answer has been selected
        <RewardPunishment
          isCorrect={userAnswers[currentQuestionIndex] === currentQuestion.correct_answer}
        />
      )}
          <div className="card lg:card-side bg-base-100 shadow-xl">
            <div className="card-body">
              <div className=" w-4/5">
                <div className="badge badge-secondary">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" className="inline-block w-4 h-4 stroke-current">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                      {currentQuestion.level} Level Assesment
                  </div>
              </div>
              <div className="question-container">
                <h2 className=" text-4xl mb-2">{currentQuestion.question}</h2>
                <ul>
                  {currentQuestion.options.map((option, index) => (
                    <li key={index}>
                      <label className=" text-xl">
                        <input
                        className="mr-2 radio-secondary radio-xs"
                          type="radio"
                          name={`question-${currentQuestionIndex}`}
                          value={option}
                          onChange={() => handleAnswerChange(option)}
                          checked={userAnswers[currentQuestionIndex] === option}
                          disabled={disabledOptions[currentQuestionIndex]}
                        />
                        {option}
                      </label>
                    </li>
                  ))}
                </ul>
                <div className="button-container">
                  {currentQuestionIndex > 0 && (
                    <button className="transition ease-in-out delay-150 btn btn-sm mt-4 mr-2 btn-outline btn-secondary hover:-translate-y-1 hover:scale-110 hover:bg-indigo-500 duration-300" onClick={handlePreviousQuestion}>Previous Question</button>
                  )}
                  {currentQuestionIndex < questions.length - 1 && (
                    <button className="transition ease-in-out delay-150 btn btn-sm mt-4 btn-outline btn-secondary hover:-translate-y-1 hover:scale-110 hover:bg-indigo-500 duration-300" onClick={handleNextQuestion}>Next Question</button>
                  )}
                </div>
              </div>
            </div>
          </div>
        </div>
    </div>
    
    </div>
    {/* {isLastQuestion && (
        <SkillsMatrix userAnswers={userAnswers} questions={questions} />
      )} */}
      <Footer />
    </>
    
  );
};

export default HomePage;
```
### Main html file (index.html) -  serves as the entry point for the entire application.
> The HTML file sets the basic structure of a web page, defines metadata, imports necessary resources (like fonts and icons), and includes a script (app.js) responsible for rendering a dynamic application within the specified root element. It's commonly used in conjunction with React or other front-end frameworks to create interactive web applications.

#### HTML Structure:
- `<!DOCTYPE html>`: Declares the document type and version of HTML.
- `<html lang="en">`: Specifies the root element of the HTML document and sets the language to English.

#### <head> Section:
- `<head>`: Contains metadata and external resources for the document.
  - `<meta charset="UTF-8" />`: Sets the character encoding to UTF-8 for proper text rendering.
  - `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`: Defines viewport settings for responsive design, adapting content to different device widths.
  - `<meta http-equiv="X-UA-Compatible" content="ie=edge" />`: Specifies the version of Internet Explorer to use for rendering.
  - **Page Title**: Sets the title of the web page (`<title>PathPioneer - GenZ IT interns</title>`).
  - **Fonts**: Imports and links to Google Fonts (Acme and Roboto).
  - **Favicon and Touch Icon**: Links to icons for the website displayed in browsers or on mobile devices.
  - **Manifest**: Links to the web app manifest file (`site.webmanifest`) for Progressive Web App (PWA) settings.

#### <body> Section:
- `<body>`: Contains the visible content of the web page.
  - `<div id="root"></div>`: Provides a root element where React or other JavaScript frameworks can mount the application.
  - `<script src="app.js"></script>`: Imports and runs the JavaScript file `app.js`, likely containing logic for a React application. This script populates content inside the `#root` div with the application's components.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=devide-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" conent="ie=edge" />
    <title>PathPioneer - GenZ IT interns</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Acme&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <link rel="apple-touch-icon" sizes="180x180" href="apple-touch-icon.png">
  <link rel="icon" type="image/png" sizes="32x32" href="favicon-32x32.png">
  <link rel="icon" type="image/png" sizes="16x16" href="favicon-16x16.png">
  <link rel="manifest" href="site.webmanifest">
  </head>
  <body>
    <div id="root"></div>
    <script src="app.js"></script>
  </body>
</html>
```
### The entry point of your React application (index.js) - where the main ReactDOM render function is called to render the app into the DOM.
> The code is responsible for rendering the React application into the DOM.
> It wraps the main App component with a ContextProvider, potentially providing authentication-related context to the entire application.
> The ReactDOM.render() function mounts the entire application into the HTML element with the ID of 'root'. This is typically the entry point of a React application where all the components are rendered.

#### Imports:
- `React`: Imports the React library.
- `ReactDOM`: Imports the ReactDOM library used for rendering React components into the DOM.
- `App`: Imports the `App` component from the `app.js` file, representing the main component of the application.
- `ContextProvider`: Imports a context provider, presumably handling authentication-related context.

#### Rendering Logic:
- `ReactDOM.render()`: This function is used to render React elements into the DOM.
  - `<ContextProvider>`: Wraps the entire `<App />` component with the `ContextProvider`, probably providing authentication-related context to the entire application.
  - `<App />`: Renders the main `App` component, which could contain the entire application structure.
- `document.getElementById('root')`: Specifies the DOM element with the ID of 'root' where the rendered components will be injected.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './app';
import { ContextProvider } from './contexts/auth';

ReactDOM.render(
  <ContextProvider>
    <App />
  </ContextProvider>
    ,
  document.getElementById('root')
);
```
### The login page (LoginPage.js) - allows registered users to login into the appliaction.
> This component represents a login page.
> It utilizes React hooks (useState, useEffect) to manage state and perform side effects.
> The form captures user email and password for login, triggering the signInWithEmail function from the authentication context.
> On successful login, it redirects the user to the home page.
> It also provides a link for users to navigate to the registration page if they don't have an account.

#### Imports:
- `React`, `useState`, `useEffect`: Imports necessary React hooks for state and side effects.
- `useAuth`: Imports a custom hook `useAuth` from the auth context, presumably for user authentication.
- `Link`: Imports the `Link` component from React Router for navigation.
- `useNavigate`: Imports the `useNavigate` hook from React Router for programmatic navigation.

#### LoginPage Component:
- **Functional Component**: `LoginPage` is a functional component representing the login page of the application.

#### State Variables and Hooks:
- `useAuth()` Hook: Destructures `user` and `signInWithEmail` from the authentication context.
- `useState()`: Manages state for email and password input fields.
- `useNavigate()` Hook: Initializes the `navigate` function from React Router for navigation.

#### Event Handling Functions:
- `handleChangeEmail`: Updates the email state when the email input changes.
- `handleChangePassword`: Updates the password state when the password input changes.
- `handleSubmit`: Handles form submission for user login. It invokes `signInWithEmail` from the authentication context with email and password, then navigates to the home page on successful login.

#### `useEffect()`:
- **Redirect on User Login**: Checks for the presence of a user. If a user is detected (logged in), it immediately navigates to the home page.

#### Render():
- **Form Markup**: Displays a login form with email and password input fields.
- **Event Handlers**: Connects input fields with state variables and event handlers.
- **Submit Button**: Submits the login form, triggering the `handleSubmit` function.
- **Link to Registration**: Provides a link to the registration page if the user doesn't have an account.

```javascript
import React, { useState, useEffect } from 'react';
import { useAuth } from './contexts/auth';
import { Link } from 'react-router-dom';
import { useNavigate } from 'react-router-dom';



const LoginPage = () => {
  const {user, signInWithEmail } = useAuth();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const navigate = useNavigate();

  const handleChangeEmail = (e) => {
    setEmail(e.target.value);
  };

  const handleChangePassword = (e) => {
    setPassword(e.target.value);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await signInWithEmail(email, password);
      navigate('/');
    } catch (error) {
      console.error('Error signing in:', error);
      // Handle error here (e.g., show error message)
    }
  };

  useEffect(() => {
    if (user) {
      navigate("/");
    }
  }, [user]);

  return (
    <>
      <div className="container bg-base-100 mx-auto mt-8 p-4 max-w-md rounded">
        <h2 className="text-2xl font-bold mb-4">Your Career Adventure Awaits</h2>
        <form className='' onSubmit={handleSubmit}>
          <div className="space-y-4">
            <div className='space-y-1'>
              <label className="label">
                <span className="label-text">Enter your email?</span>
              </label>
              <input
                type="email"
                className="input input-bordered input-primary w-full"
                placeholder="Email"
                value={email}
                onChange={handleChangeEmail}
                required
              />
            </div>
            <div className='space-y-1'>
              <label className="label">
                <span className="label-text">Enter your password?</span>
              </label>
              <input
                type="password"
                className="input input-bordered input-primary w-full"
                placeholder="Password"
                value={password}
                onChange={handleChangePassword}
                required
              />
            </div>
            <div className='space-y-1'>
              <button className="btn-primary w-full py-2 rounded-lg bg-primary-500 hover:bg-primary-600 text-white" type="submit">
                Sign In
              </button>
            </div>
          </div>
        </form>
        <p className="mt-4 mx-auto text-sm">
          Don't have an account? <Link to="/register" className="link link-primary">Sign up here</Link>.
        </p>
      </div>
    </>
  );
};

export default LoginPage;
```
### The Reset password page (ResetPassword.js) - Allows users to reset/update their password.
> This component represents a page for resetting a user's password.
> It utilizes React hooks (useState) to manage the state of the email input field.
> The user enters their email, triggering the resetPassword function from the authentication context upon button click.
> Upon successful submission, it alerts the user about the password reset email being sent.
> It's a simple form page interacting with the authentication context to handle the password reset functionality.

#### Imports:
- `React`, `useState`: Imports React and the `useState` hook for managing state within functional components.
- `useAuth`: Imports the `useAuth` hook from the auth context, presumably for authentication-related functionalities.

#### ResetPasswordPage Component:
- **Functional Component**: `ResetPasswordPage` is a functional component representing the page for resetting a user's password.

#### State Variables and Hooks:
- `useAuth()` Hook: Destructures `resetPassword` from the authentication context.
- `useState()` Hook: Manages state for the email input field.

#### Event Handling Function:
- `handleResetPassword`: Asynchronously triggers the `resetPassword` function from the authentication context with the email state value. Upon success, it alerts the user that a password reset email has been sent. If an error occurs, it logs the error to the console.

#### Render():
- **Form Markup**: Displays an input field for the user's email address and a button to reset the password.
- **State Binding and Event Handling**: Connects the email input field to state (`email`) and the `onChange` event handler to update the email state.
- **Button**: Calls the `handleResetPassword` function when clicked to trigger the password reset process.

```javascript
import React, { useState } from 'react';
import { useAuth } from './contexts/auth';

const ResetPasswordPage = () => {
  const { resetPassword } = useAuth();
  const [email, setEmail] = useState('');

  const handleResetPassword = async () => {
    try {
      await resetPassword(email);
      alert('Password reset email sent. Please check your inbox.');
    } catch (error) {
      console.error('Error sending password reset email:', error);
      // Handle error here (e.g., show error message)
    }
  };

  return (
    <div className="container mx-auto mt-8 p-4">
      <h2 className="text-2xl font-bold mb-4">Reset Password</h2>
      <input
        type="email"
        className="w-full p-2 mb-4 rounded border"
        placeholder="Email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button className="btn-primary w-full" onClick={handleResetPassword}>Reset Password</button>
    </div>
  );
};

export default ResetPasswordPage;

```
### The Register page (SignUpPage.js) - Allows users to be added/created to the application.
> This component is a sign-up form that interacts with the authentication context to register new users.
> It uses React hooks for state management and navigation from React Router.
> Form submission triggers the signUpWithEmailAndPassword function from the authentication context to handle user registration.
> Additionally, it checks if the passwords match and provides a link to redirect users to the login page if they already have an account.

#### Imports:
- `React`, `useState`, `useEffect`: Imports React and necessary hooks (`useState`, `useEffect`) for managing state and side effects within functional components.
- `useNavigate`, `Link`: Imports navigation-related functionalities from React Router.
- `useAuth`: Imports the `useAuth` hook from the auth context.

#### SignUpPage Component:
- **Functional Component**: Represents the sign-up page for users.

#### State Variables and Hooks:
- `useAuth()` Hook: Destructures `user` and `signUpWithEmailAndPassword` from the authentication context.
- `useNavigate()` Hook: Initializes the `navigate` function for programmatic navigation.
- `useState()` Hook: Manages form data for `email`, `password`, and `confirmPassword` inputs.

#### Event Handling Functions:
- `handleChange`: Updates the form data state based on the input's name and value.
- `handleSubmit`: Handles the form submission:
  - Checks if the password and confirmPassword match.
  - Calls `signUpWithEmailAndPassword` from the authentication context with the email and password.
  - Redirects to the login page upon successful signup.
  - Logs any signup errors to the console.

#### Effects:
- `useEffect`: Monitors changes in the user state and redirects to the home page if a user is already authenticated.

#### Render():
- **Form Markup**: Displays input fields for `email`, `password`, and `confirmPassword`.
- **State Binding and Event Handling**: Connects input fields to state (`formData`) and handles changes (`onChange`).
- **Submit Button**: Triggers `handleSubmit` on form submission.
- **Link to Login Page**: Provides a link for users to navigate to the login page if they already have an account.

```javascript
import React, { useState, useEffect } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import { useAuth } from './contexts/auth';
import './app.css';

const SignUpPage = () => {
  const { user, signUpWithEmailAndPassword } = useAuth();
  const navigate = useNavigate();
  const [formData, setFormData] = useState({
    email: '',
    password: '',
    confirmPassword: '',
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prevData) => ({
      ...prevData,
      [name]: value,
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    // Check if password matches confirmPassword
    if (formData.password !== formData.confirmPassword) {
      alert('Passwords do not match. Please try again.');
      return;
    }

    try {
      // Call the signUpWithEmailAndPassword function from the context provider
      await signUpWithEmailAndPassword(formData.email, formData.password);
      // Redirect the user after successful signup
      navigate('/login'); // Redirect to the login page
    } catch (error) {
      // Handle signup errors (for example, display an error message to the user)
      console.error('Error signing up:', error);
    }
  };

  useEffect(() => {
    if (user) {
      navigate('/');
    }
  }, [user]);

  return (
    <div className="container bg-base-100 mx-auto mt-8 p-4 max-w-md rounded">
      <h2 className="text-2xl font-bold mb-4 text-gray-600">Start Your Career Quest</h2>
      <form onSubmit={handleSubmit}>
        <div className="space-y-4">
          <div className="space-y-1">
            <label className="label">
              <span className="label-text">What is your email?</span>
            </label>
            <input
              type="email"
              name="email"
              value={formData.email}
              onChange={handleChange}
              className="input input-bordered input-primary w-full"
              required
            />
          </div>
          <div className="space-y-1">
            <label className="label">
              <span className="label-text">Password</span>
            </label>
            <input
              type="password"
              name="password"
              value={formData.password}
              onChange={handleChange}
              className="input input-bordered input-primary w-full"
              required
            />
          </div>
          <div className="space-y-1">
            <label className="label">
              <span className="label-text">Repeat your password</span>
            </label>
            <input
              type="password"
              name="confirmPassword"
              value={formData.confirmPassword}
              onChange={handleChange}
              className="input input-bordered input-primary w-full"
              required
            />
          </div>
          <button
            type="submit"
            className="btn-primary w-full py-2 rounded-lg bg-primary-500 hover:bg-primary-600 text-white"
          >
            Sign Up
          </button>
        </div>
      </form>
      <p className="mt-4 text-sm">
        Already have an account? <Link to="/login" className="link link-primary">Sign in here</Link>.
      </p>
    </div>
  );
};

export default SignUpPage;

``` 
# pathpioneer/
## firebase (config.js) - For setting up firebase configuration
> The setup for Firebase initialization, authentication, and the configuration object (firebaseConfig). It emphasizes the initialization process, authentication service retrieval, and the required configuration settings for Firebase project setup, You can replace placeholder values with your actual Firebase credentials.

#### Firebase Initialization:
- `initializeApp`: This function initializes the Firebase app using the provided configuration object (`firebaseConfig`).
  - `firebaseConfig` contains various keys (`apiKey`, `authDomain`, `projectId`, etc.) essential for Firebase's configuration. Replace these values with the actual credentials obtained from Firebase console for your project.

#### Firebase Authentication Setup:
- `getAuth`: Retrieves the authentication service from the initialized Firebase app (`app`).
- `auth`: This variable holds the initialized authentication service, which is then exported for usage across the application.

#### Firebase Configuration Object (`firebaseConfig`):
- `ApiKey`, `AuthDomain`, `ProjectId`, etc.: These properties hold the configuration settings for your Firebase project.
  - Replace `YOUR_API_KEY_HERE`, `YOUR_AUTH_DOMAIN_HERE`, etc., with the actual values obtained from your Firebase project settings in the Firebase Console.


```javascript
import { initializeApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';

const firebaseConfig = {
  apiKey: 'YOUR_API_KEY_HERE',
  authDomain: 'YOUR_AUTH_DOMAIN_HERE',
  projectId: 'YOUR_PROJECT_ID_HERE',
  storageBucket: 'YOUR_STORAGE_BUCKET_HERE',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID_HERE',
  appId: 'YOUR_APP_ID_HERE',
  measurementId: 'YOUR_MEASUREMENT_ID_HERE',
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);

export { auth };

```