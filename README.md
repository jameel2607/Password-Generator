# Password Generator

A simple and interactive Password Generator built with **React** and **Tailwind CSS**. This project is designed to help beginners learn the fundamental concepts of React and Tailwind CSS while building a practical utility application.

## Features

- **Adjustable Password Length**: Set password length between 6 and 100 characters using the slider
- **Number Inclusion**: Toggle to include numbers (0-9) in your password
- **Special Character Inclusion**: Toggle to include special characters like `!@#$%^&*()-_=+~`{[}]|'?`
- **Copy to Clipboard**: One-click copy functionality for generated passwords
- **Responsive Design**: Clean, modern UI that works on different screen sizes

## Tech Stack

- **React** - UI library for building the interface
- **Vite** - Fast build tool and development server
- **Tailwind CSS v4** - Utility-first CSS framework
- **ESLint** - Code linting for quality and consistency

## Getting Started

### Prerequisites

- Node.js (version 14 or higher recommended)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd PasswordGenerator
```

2. Install dependencies:
```bash
npm install
```

### Running the Application

Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Building for Production

Create a production build:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Project Structure

```
PasswordGenerator/
├── public/                 # Static assets
├── src/
│   ├── assets/             # Images and static files
│   ├── App.jsx             # Main component with password logic
│   ├── App.css             # Component-specific styles (empty)
│   ├── index.css           # Tailwind CSS import
│   └── main.jsx            # Application entry point
├── index.html              # HTML template
├── package.json            # Project dependencies
├── vite.config.js          # Vite configuration
└── eslint.config.js        # ESLint configuration
```

## Key Concepts Learned

This project covers essential React and Tailwind concepts:

### React Concepts
- **useState Hook**: Managing password length, number/special character toggles, and the generated password
- **useEffect Hook**: Automatically regenerating password when settings change
- **useCallback Hook**: Optimizing callback functions for better performance
- **useRef Hook**: Referencing the password input for clipboard operations
- **Component Structure**: Building modular, reusable components
- **Event Handling**: Managing user interactions (clicks, changes)

### Tailwind CSS Concepts
- **Utility Classes**: Using Tailwind's utility-first approach for styling
- **Flexbox Layout**: Creating flexible layouts with `flex`, `justify-evenly`, `gap-x-2`
- **Colors**: Applying colors like `bg-gray-800`, `text-orange-500`
- **Responsive Design**: Building responsive UIs with Tailwind classes
- **Component Styling**: Styling buttons, inputs, and form elements

## Code Overview

### Main Component (`App.jsx`)

The main component handles:
- State management for password settings
- Password generation logic
- Clipboard copy functionality
- UI rendering with Tailwind CSS

### Password Generation Logic

```javascript
// Character set based on user preferences
let str = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
if (numberAllowed) str += "0123456789";
if (charAllowed) str += "!@#$%^&*()-_=+~`{[}]|'?";

// Random character selection
for (let i = 1; i <= length; i++) {
  let char = Math.floor(Math.random() * str.length + 1);
  pass += str.charAt(char);
}
```

## Customization

### Adding More Character Types

To add symbol support, modify the character set in [`App.jsx`](src/App.jsx:14):

```javascript
if (symbolAllowed) str += Symbols; // Add your desired symbols
```

### Styling Changes

Modify Tailwind classes in [`App.jsx`](src/App.jsx:34) to customize the appearance.

## Linting

Run ESLint to check for code quality issues:
```bash
npm run lint
```

## Contributing

This is a learning project, but suggestions for improvements are welcome!

## License

This project is open source and available for educational purposes.
