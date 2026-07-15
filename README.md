# Online Voting Application

An interactive student council voting application built with plain HTML, CSS, and JavaScript. The project presents a clean voting interface for a college election, lets voters select candidates for each position, plays a confirmation sound on successful submission, and displays winners after voting is closed.

## Overview

This application is designed for a student council election workflow. It allows users to:

- Start and close the voting process
- Select one candidate for each position
- Submit a complete vote only when all positions are filled
- Review election results after voting ends
- Display winners or tied candidates for each position

The project is fully client-side, so it runs directly in the browser without any backend server or database.

## Key Features

- Responsive, form-based voting interface
- Candidate photos displayed beside each option
- Vote validation to ensure all positions are selected before submission
- Voting status control with `Start Voting` and `Close Voting`
- Success feedback using an audio beep
- Result summary with winner calculation
- Tie handling when candidates receive equal votes
- Clean visual layout with custom styling and gradients

## Technologies Used

- HTML5
- CSS3
- JavaScript

## How It Works

1. The page loads with the voting form hidden until voting is started.
2. The user clicks `Start Voting` to begin the election process.
3. The voter selects one candidate for each position.
4. When `Submit Vote` is clicked, the script verifies that every position has a selection.
5. If any position is missing, the submission is blocked and the user is alerted.
6. If all selections are complete, the vote is recorded in memory and a confirmation sound plays.
7. When `Close Voting` is clicked, the form is hidden and the results are displayed.
8. The app calculates the winner for each position, including tie cases.

## Project Structure

```text
Vote-APP-main/
|-- assets/
|   |-- afreen begum.jpg
|   |-- afreen taj.jpg
|   |-- anjum.jpg
|   |-- ayesha.jpg
|   |-- ayeshasiddiqua.jpg
|   |-- beep.mp3
|   |-- bg.jpg
|   |-- download.jpeg
|   |-- fariha.jpg
|   |-- hafsa hunain.jpg
|   |-- hajira tabassum.jpg
|   |-- hajiramutahira.jpg
|   |-- humera.jpg
|   |-- iffat.jpg
|   |-- juweriya.jpg
|   |-- logo2.jpg
|   |-- mahtab.jpg
|   |-- rabia.jpg
|   |-- saba.jpg
|   |-- sadiya.jpg
|   |-- saquiba.jpg
|   |-- shaista.jpg
|   `-- tarannum.jpg
|-- index.html
|-- script.js
|-- style.css
`-- README.md
```

## File Details

### `index.html`

The main HTML file containing:

- College title and election heading
- Start and close voting buttons
- Candidate fields for each position
- Candidate profile images from the `assets` folder
- Result containers
- Audio element for the confirmation beep

### `style.css`

Handles the visual styling for the application:

- Page background gradient
- Card-like container layout
- Styled fieldsets and labels
- Circular candidate images
- Button styling and hover animations
- Winner highlighting in the results section

### `script.js`

Contains the application logic:

- Vote state management
- Voting start and end controls
- Form submission validation
- Vote counting
- Winner calculation
- Tie detection
- Result rendering
- Confirmation audio playback

### `assets/`

Stores all media used by the application:

- College logo
- Candidate photos
- Background images
- Sound effect for successful vote submission

## Setup Instructions

### Option 1: Open Locally

1. Download or clone the repository.
2. Open `index.html` in any modern browser.
3. Start voting using the buttons on the page.

### Option 2: Use a Local Server

If you prefer running the project through a local server:

1. Open the project folder in your code editor.
2. Use a lightweight server extension or tool such as Live Server.
3. Launch `index.html` from the server.

## Usage Guide

### To Cast a Vote

1. Click `Start Voting`.
2. Choose one candidate for each position.
3. Click `Submit Vote`.

### To Stop Voting and See Results

1. Click `Close Voting`.
2. The vote form will be hidden.
3. The results section will show the final tally and winners.

## Important Notes

- Voting data is stored only in memory.
- Refreshing the page resets all votes.
- The application is intended as a front-end demonstration of a voting workflow.
- Candidate names and photos are hardcoded in `index.html`.

## Future Improvements

Possible enhancements for a production-ready version:

- Add backend storage for persistent vote records
- Implement user authentication
- Prevent duplicate voting per user
- Add admin panel for election management
- Export results to CSV or PDF
- Store election data in a database
- Improve accessibility and keyboard navigation

## Author

Created for the Huda National A, C & S Degree College student council election workflow.

## License

No license has been specified yet. Add one if you want to share or reuse the project publicly.
