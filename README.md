# AI Question Generator (Questionator)

This is a fun and interactive web application designed for students to generate customized practice questions, helping them prepare effectively for exams. By entering a topic of their choice, providing a model question, or uploading an image of a question, the AI intelligently generates relevant practice questions with variations in numerical values and details, ensuring comprehensive learning.

## 🚀 Features

- **Topic-Based Generation:** Enter any topic, and the AI will generate a detailed practice question with specific numerical values.
- **Question Modification:** Provide an existing question, and the AI will create a similar problem by changing only the numerical values while maintaining the structure and question type.
- **Image-to-Question:** Upload a photo of a question (e.g., from a textbook or worksheet), and the AI will analyze it to generate a similar practice question.
- **Popular Topics Tracking:** The app tracks the most frequently requested topics using a local database and can display the top popular topics.

## 🛠️ Tech Stack

### Backend
- **Node.js** with **Express.js**: Handles API routing, server logic, and static file serving.
- **SQLite3**: A lightweight database used to store and track popular question topics.
- **Google Generative AI (Gemini 1.5 Flash)**: Powers the intelligent question generation, modification, and image analysis.

### Frontend
- **HTML/CSS/Vanilla JavaScript**: Clean and interactive user interface served from the `public` directory.

## 📋 Prerequisites

To run this project locally, you need:
- Node.js (v14 or higher)
- npm (Node Package Manager)
- A Google Gemini API Key

## ⚙️ Installation & Setup

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone <repository-url>
   cd AI_Question_Generator
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   Create a `.env` file in the root directory and add your Google Gemini API key:
   ```env
   API_KEY=your_gemini_api_key_here
   ```

4. **Start the server**:
   ```bash
   npm start
   ```

5. **Access the application**:
   Open your browser and navigate to `http://localhost:3000`.

## 📂 Project Structure

- `server.js`: The main entry point for the Express backend, containing routes and AI logic.
- `public/`: Contains static frontend assets (HTML, CSS, JS).
- `database.db`: The SQLite database file (auto-generated upon running) storing topic query counts.
- `.env`: Configuration file for environment variables (not tracked in version control).

---
*Happy studying and practicing!*
