# 📝 Simple Single-Page Note Editor

A minimalist, responsive web application for quickly editing and saving a single note directly in the browser. This project showcases basic DOM manipulation, event handling, and content persistence simulation using vanilla JavaScript.

## ✨ Features

- **Inline Editing:** Edit the note content directly on the page using the standard `contenteditable` attribute.
- **Status Feedback:** Provides instant feedback (`Note saved successfully!`) when changes are detected and the user clicks away from the editor.
- **Change Detection:** Prevents unnecessary "save" status messages if the user edits the note but makes no actual changes.
- **Accessibility:** Includes `aria-label` and `aria-live` regions for improved accessibility.
- **Clean Design:** Simple, readable layout using basic CSS for a distraction-free experience.

## 🚀 Technologies Used

- **HTML5:** Structure and accessibility (`contenteditable`, `aria-live`).
- **CSS3:** Styling and basic responsiveness.
- **Vanilla JavaScript:** DOM access, event listeners (`focus`, `blur`, `DOMContentLoaded`), and state management.

## 🛠️ Installation and Setup

This is a front-end only project and requires no server or complex setup.

1.  **Clone the Repository (or download the files):**
    ```bash
    git clone [YOUR_REPOSITORY_URL]
    cd [PROJECT_FOLDER_NAME]
    ```
2.  **Open the File:**
    Locate the `index.html` file in your project folder and open it directly in any modern web browser (e.g., Chrome, Firefox, Safari).

## 💡 How to Use

1.  **Open the application** in your web browser.
2.  **Click or Tap** on the note card text. The default text can be instantly modified.
3.  **Edit the Content.** Type or paste your desired note.
4.  **Save the Note.** Click or tap outside of the note card (this triggers the `blur` event).
5.  **Check Status.** The status message below the card will briefly display: `Note saved successfully!`

## 📚 Project Structure

The project is structured into three files:

. ├── index.html # The main application layout and content. ├── styles.css # All styling for the note card and page layout. └── script.js # JavaScript logic for editing, change detection, and status updates.

## ✅ Future Enhancements

- Implement **local storage** to truly persist the note content across browser sessions.
- Add **Markdown support** for rich text formatting.
- Include a **Character Count** display.
- Implement a visual **"Save" button** instead of relying solely on the `blur` event.
