# Documentation - Interactive Quiz Application

## Table of Contents
1. [Project Overview](#project-overview)
2. [File Structure](#file-structure)
3. [Code Architecture](#code-architecture)
4. [JavaScript Core Functions](#javascript-core-functions)
5. [DOM Elements](#dom-elements)
6. [Quiz Data Structure](#quiz-data-structure)
7. [State Management](#state-management)
8. [Styling & CSS Classes](#styling--css-classes)
9. [How to Add New Questions](#how-to-add-new-questions)
10. [How to Modify Features](#how-to-modify-features)
11. [Troubleshooting](#troubleshooting)

---

## Project Overview

The Interactive Quiz Application is a web-based quiz system built using vanilla HTML, CSS, and JavaScript. It provides an interactive experience where users answer multiple-choice questions, receive immediate feedback, and get a final score at the end.

**Technology Stack:**
- HTML5 for semantic structure
- CSS3 for responsive styling
- Vanilla JavaScript (ES6+) for interactivity
- No external frameworks or dependencies

---

## File Structure

```
Interactive Quiz Application/
├── index.html          # Main HTML file with DOM structure
├── style.css           # Stylesheet with all visual styling
├── script.js           # Main application logic and quiz functionality
├── README.md           # Project overview and scope
├── DEVELOPER_GUIDE.md  # This file - Technical documentation
├── output images/      # Directory containing screenshots and outputs
└── screenshots/        # Directory for project screenshots
```

---

## Code Architecture

The application follows a modular, function-based architecture with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│      Quiz Data (questions array)        │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│    State Management (currentQuestion,   │
│         score, etc.)                    │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│    Core Functions:                      │
│    - startQuiz()                        │
│    - showQuestion()                     │
│    - selectAnswer()                     │
│    - showScore()                        │
│    - handleNextButton()                 │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│       DOM Elements Updated              │
│    (questionElement, answer buttons,    │
│     nextButton)                         │
└─────────────────────────────────────────┘
```

---

## JavaScript Core Functions

### `startQuiz()`
**Purpose:** Initializes the quiz application
- Resets `currentQuestionIndex` to 0
- Resets `score` to 0
- Sets next button text to "Next"
- Calls `showQuestion()` to display the first question

**Usage:** Called when the page loads and when the user restarts the quiz

```javascript
startQuiz();
```

---

### `showQuestion()`
**Purpose:** Displays the current question and dynamically generates answer buttons
- Calls `resetState()` to clear previous content
- Gets the current question from the `questions` array
- Updates the question text in the DOM
- Creates a button for each answer option
- Attaches click handlers to each button

**Flow:**
1. Clear previous question/buttons
2. Calculate question number (1-based indexing)
3. Set question text in DOM
4. Loop through answers and create buttons
5. Add click event listener to each button

---

### `resetState()`
**Purpose:** Clears the answer buttons area and hides the next button
- Sets `nextButton.style.display = "none"`
- Removes all child elements from `answerButtonsElement`

**Used by:** `showQuestion()`, `showScore()`

---

### `selectAnswer(e)`
**Purpose:** Handles user's answer selection and provides visual feedback
- Gets the clicked button from event target
- Checks if the answer is correct using `dataset.correct`
- Adds "correct" or "incorrect" CSS class to the selected button
- Increments score if answer is correct
- Reveals the correct answer to all buttons
- Disables all buttons to prevent multiple selections
- Shows the next button

**Visual Feedback:**
- **Correct answer:** Green button (CSS class: `correct`)
- **Incorrect answer:** Red button (CSS class: `incorrect`)
- **Correct answer display:** Always shown after selection

---

### `showScore()`
**Purpose:** Displays the final score and converts next button to restart button
- Calls `resetState()` to clear the quiz area
- Sets question element to display final score message
- Changes next button text to "Play Again"
- Shows the next button

**Message Format:** `You scored X out of Y!`

---

### `handleNextButton()`
**Purpose:** Advances to the next question or shows final score
- Increments `currentQuestionIndex`
- If more questions exist: calls `showQuestion()`
- If no more questions: calls `showScore()`

---

## DOM Elements

These are the HTML elements that the JavaScript manipulates:

| Element ID | Variable Name | Purpose |
|------------|---------------|---------|
| `question` | `questionElement` | Displays current question text |
| `answer-buttons` | `answerButtonsElement` | Container for answer option buttons |
| `next-btn` | `nextButton` | Navigation button for next question/restart |

**Selection Code:**
```javascript
const questionElement = document.getElementById("question");
const answerButtonsElement = document.getElementById("answer-buttons");
const nextButton = document.getElementById("next-btn");
```

---

## Quiz Data Structure

### Question Object Format

Each question in the `questions` array follows this structure:

```javascript
{
  question: "What is the capital of France?",
  answers: [
    { text: "London", correct: false },
    { text: "Berlin", correct: false },
    { text: "Paris", correct: true },
    { text: "Madrid", correct: false }
  ]
}
```

**Properties:**
- `question` (string): The question text displayed to the user
- `answers` (array): Array of answer objects
  - `text` (string): The answer option text displayed on button
  - `correct` (boolean): Whether this is the correct answer

**Important Notes:**
- Exactly one answer should have `correct: true`
- `answers` array typically contains 4 options
- Question order matters - questions appear in array order

---

## State Management

The application maintains the following global variables:

```javascript
let currentQuestionIndex = 0;  // Tracks which question is being displayed (0-based)
let score = 0;                // Tracks number of correct answers
```

**State Flow:**
```
Initial: currentQuestionIndex = 0, score = 0
    ↓
User selects answer → score increments if correct
    ↓
User clicks Next → currentQuestionIndex increments
    ↓
Repeat until currentQuestionIndex >= questions.length
    ↓
Final: show score and offer restart
    ↓
User clicks "Play Again" → Reset to initial state
```

---

## Styling & CSS Classes

The application uses the following CSS classes for styling:

| Class Name | Applied To | Purpose |
|-----------|-----------|---------|
| `correct` | Button | Highlights correct answer in green |
| `incorrect` | Button | Highlights wrong answer in red |
| `btn` | Button | Base styling for answer buttons |
| `app` | Div | Main container styling |
| `quiz` | Div | Quiz content area styling |

**Button States:**
- **Disabled state:** `button.disabled = true` - Prevents clicking after answer selected
- **Hidden state:** `nextButton.style.display = "none"` - Hides until answer selected
- **Visible state:** `nextButton.style.display = "block"` - Shows after answer selected

---

## How to Add New Questions

### Step 1: Open `script.js`

### Step 2: Locate the `questions` array (at the top of the file)

### Step 3: Add a new question object before the closing bracket

```javascript
const questions = [
  // ... existing questions ...
  {
    question: "What is your new question?",
    answers: [
      { text: "Option 1", correct: false },
      { text: "Option 2", correct: false },
      { text: "Option 3", correct: true },  // Mark the correct answer
      { text: "Option 4", correct: false }
    ]
  }
];
```

### Step 4: Ensure exactly one answer has `correct: true`

### Step 5: Save the file and refresh the browser

**Tips:**
- Questions appear in the order they're listed in the array
- You can have more or fewer than 4 answers, but 4 is standard
- The question numbering automatically adjusts based on array length

---

## How to Modify Features

### Change the Quiz Title

**File:** `index.html`
**Find:** `<h1>It's Quiz Time</h1>`
**Change to:** `<h1>Your New Title Here</h1>`

### Adjust Colors for Correct/Incorrect Answers

**File:** `style.css`
**Find:** The `.correct` and `.incorrect` CSS rules
**Modify:** The `background-color` property

Example:
```css
.correct {
    background-color: #90EE90;  /* Light green */
}

.incorrect {
    background-color: #FFB6C6;  /* Light red */
}
```

### Change Button Styling

**File:** `style.css`
**Find:** The `.btn` CSS rule
**Modify:** Properties like `padding`, `margin`, `font-size`, `border-radius`, etc.

### Add Sound Effects

Add a new function in `script.js`:
```javascript
function playSound(soundType) {
    // Use Web Audio API or HTML5 Audio element
    const audio = new Audio(`sounds/${soundType}.mp3`);
    audio.play();
}
```

Then call it in `selectAnswer()`:
```javascript
if (isCorrect) {
    playSound('correct');
    // ... rest of code
}
```

### Add a Timer

Modify `showQuestion()`:
```javascript
let timeLeft = 30;  // 30 seconds per question
const timer = setInterval(() => {
    timeLeft--;
    if (timeLeft <= 0) {
        clearInterval(timer);
        selectAnswer({ target: { dataset: { correct: false } } });
    }
}, 1000);
```

### Store Score in LocalStorage

Add after `showScore()`:
```javascript
function showScore() {
    resetState();
    const percentage = (score / questions.length) * 100;
    questionElement.innerHTML = `You scored ${score} out of ${questions.length}! (${percentage.toFixed(1)}%)`;
    
    // Save to localStorage
    const attempts = JSON.parse(localStorage.getItem('quizAttempts')) || [];
    attempts.push({
        score: score,
        date: new Date().toLocaleString()
    });
    localStorage.setItem('quizAttempts', JSON.stringify(attempts));
    
    nextButton.innerHTML = "Play Again";
    nextButton.style.display = "block";
}
```

---

## Troubleshooting

### Issue: Questions Not Displaying

**Check:**
1. Are the question objects correctly formatted in the `questions` array?
2. Does each question have a `question` property and `answers` array?
3. Are there any JavaScript console errors? (Press F12 to open Developer Tools)

**Solution:**
```javascript
// Correct format:
{ question: "...", answers: [...] }

// Incorrect format:
{ que: "...", ans: [...] }  // Wrong property names
```

---

### Issue: Answers Not Changing Color

**Check:**
1. Is the CSS for `.correct` and `.incorrect` defined in `style.css`?
2. Are buttons getting the CSS class applied? (Check in Developer Tools)
3. Is there conflicting CSS overriding the colors?

**Debug:**
Open Developer Tools (F12) and inspect the answer button after clicking:
```html
<button class="btn correct">Paris</button>
```

If the class isn't there, the JavaScript isn't running. Check for errors in the console.

---

### Issue: Next Button Not Appearing

**Check:**
1. Is `selectAnswer()` being called when a button is clicked?
2. Check if `nextButton.style.display = "block"` is in `selectAnswer()`

**Debug:**
Add console logging:
```javascript
function selectAnswer(e) {
    console.log("Answer selected:", e.target.textContent);
    // ... rest of code
    nextButton.style.display = "block";
    console.log("Next button display:", nextButton.style.display);
}
```

---

### Issue: Score Not Counting Correctly

**Check:**
1. Is the button's `dataset.correct` attribute being set? 
2. Check if `isCorrect` variable is evaluating correctly

**Debug:**
```javascript
const isCorrect = selectedBtn.dataset.correct === "true";
console.log("Dataset correct value:", selectedBtn.dataset.correct);
console.log("Is correct:", isCorrect);

if (isCorrect) {
    score++;
    console.log("Score increased to:", score);
}
```

---

### Issue: Page Not Loading / Blank Screen

**Check:**
1. All three files (HTML, CSS, JS) are in the same directory
2. File paths in `<link>` and `<script>` tags are correct
3. No syntax errors in JavaScript (check console - F12)

**Solution:**
Refresh the page and check the browser console for errors.

---

## Development Tips

1. **Use Browser DevTools:** Press F12 to open Developer Tools for debugging
2. **Console Logging:** Use `console.log()` to debug variable values
3. **Inspect Elements:** Right-click on elements to inspect HTML/CSS
4. **Test Incrementally:** Make one change at a time and test
5. **Version Control:** Consider using Git to track changes
6. **Code Comments:** Add comments explaining complex logic
7. **Modular Functions:** Break large functions into smaller, reusable functions

---

## Performance Considerations

- The application is lightweight with no external dependencies
- All data is stored in memory (array) - no database needed
- Consider using questions from an external API for scalability
- Minify CSS and JavaScript for production deployment
- Optimize images if using custom backgrounds

---

## Browser Compatibility

The application uses standard ES6 JavaScript features:
- **Compatible with:** Chrome, Firefox, Safari, Edge (all modern versions)
- **IE 11:** Not fully supported due to ES6 syntax
- **Mobile:** Fully responsive (adjust viewport in CSS if needed)

---

## Future Enhancement Ideas

1. **Difficulty Levels:** Add easy, medium, hard question sets
2. **Question Categories:** Filter questions by topic
3. **Timed Mode:** Add countdown timer for each question
4. **Leaderboard:** Track high scores using LocalStorage
5. **Question Pool:** Randomly select questions from a larger pool
6. **Analytics:** Track which questions are most frequently missed
7. **Accessibility:** Add ARIA labels for screen readers
8. **Dark Mode:** Add theme toggle capability

---

**Last Updated:** 2026-07-03  
**Version:** 1.0  
**Author:** Developer Documentation Team
