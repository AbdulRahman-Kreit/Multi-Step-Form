# Frontend Mentor - Multi-step form solution

This is a solution to the [Multi-step form challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/multistep-form-YVAnSdqQBJ).

## Overview

### The Challenge

Users should be able to:

* Complete each step of the sequence
* Go back to a previous step to update their selections
* See a summary of their selections on the final step and confirm their order
* View the optimal layout for the interface depending on their device's screen size
* See hover and focus states for all interactive elements on the page
* Receive form validation messages if:
  * A field has been missed
  * The email address is not formatted correctly
  * A step is submitted, but no selection has been made

### Features Implemented

* **4-Step Interactive Flow:** Personal info, plan selection (with monthly/yearly billing toggle), add-ons selection, and a dynamic summary view.
* **Smooth Animations:** Fluid step transitions and interactive UI feedback powered by Framer Motion.
* **Centralized State Management:** Built with React Context API and `useReducer` to manage active steps, form data, billing period, and validation errors predictably.
* **Persistent Progress:** Automatically saves form inputs, active step, and billing cycle preferences to `localStorage` so progress isn't lost on refresh.
* **Step-by-Step Validation:** Validates required fields, email format, and phone number format before allowing progression to the next step.

## Built With

* **React** – Component-based UI and state management (`Context API`, `useReducer`, `useState`, `useEffect`)
* **TypeScript** – Static typing for form data, reducer actions, context contracts, and validation helpers
* **Tailwind CSS** – Utility-first styling and responsive mobile-first layout
* **Framer Motion** – Smooth step transitions and micro-interactions
* **Lucide React** – Clean, consistent UI icons

## Project Structure

```
Multi-Step-Form/
└── src/
    ├── components/     # Step views, sidebar navigation, summary, and UI elements
    ├── context/        # StepProvider with Context API + useReducer state management
    ├── utils/          # TypeScript types and step validation logic
    └── App.tsx         # Main application layout and step orchestration
```

## Getting Started

### Prerequisites

* Node.js (v18+ recommended)
* npm (or your preferred package manager)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/AbdulRahman-Kreit/Multi-Step-Form.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Multi-Step-Form
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

## What I Learned

* Structuring multi-step form state cleanly with `useReducer` and React Context without over-engineering external form libraries for a focused 4-step workflow.
* Keeping validation logic decoupled in pure TypeScript helper functions so reducer transitions remain predictable and easy to maintain.
* Enhancing multi-step transitions and interactive UI states with Framer Motion.
* Persisting multi-step state safely to `localStorage` with fallback handling.