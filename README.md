# ✏️ Scribble: A Simple Slate Utility Chrome Extension

Scribble is a minimalist, dark-themed Chrome extension designed for rapid note-taking and temporary text storage. It provides an immediate, persistent space for quick copy-pastes, code snippets, or thoughts, accessible instantly from your browser toolbar.

## ✨ Features

* **Dark Mode UI:** A clean, dark interface (`#282828` background) that is easy on the eyes.
* **Automatic Persistence:** Your content is automatically saved to Chrome's local storage with every keystroke, ensuring it is preserved even if the extension popup is closed or the browser is restarted.
* **Instant Access:** Simple, focused design optimized for speed.
* **Clear Functionality:** A dedicated "Clear" button to wipe the text area and permanently remove the content from storage.
* **Text Export:** Easily save your scribble content directly to your computer as a date-stamped `.txt` file.

## ⚙️ Installation

To install and run this extension locally in Chrome:

1.  **Project Files:** Ensure you have the following files in a single folder:
    * `manifest.json`
    * `index.html` (The popup UI)
    * `styles.css` (The dark-mode styling)
    * `script.js` (The core functionality)
2.  **Open Extensions Page:** Navigate to `chrome://extensions/` in your Chrome browser.
3.  **Enable Developer Mode:** Toggle the **Developer mode** switch (usually in the top-right corner).
4.  **Load Unpacked:** Click the **Load unpacked** button.
5.  **Select Folder:** Select the folder containing your extension files.

The "Scribble" icon will now appear in your browser's toolbar.

## 📂 Project Structure

| File Name | Purpose | Key Elements |
| :--- | :--- | :--- |
| `manifest.json` | Configuration file (Manifest V3). Includes the crucial `storage` permission for persistence. | `"default_popup": "index.html"`, `"permissions": ["storage"]` |
| `index.html` | The main UI of the extension popup. | `<textarea id="ScribbleSpace">`, `<button id="clearButton">`, `<button id="saveButton">` |
| `styles.css` | Handles the dark-mode styling and layout. | `body { background-color: #282828; }`, `.button-grp { display: flex; }` |
| `script.js` | Contains all JavaScript functions. | `loadContent()`, `saveContent()`, `clearContent()`, `downloadContent()` |

## 💡 How It Works (Technical Overview)

### Data Persistence

The automatic saving is handled by the `chrome.storage.local` API, enabled by the `"storage"` permission in `manifest.json`.

* **Saving:** The `input` event on the `<textarea>` triggers `saveContent()`, storing the data persistently.
* **Loading:** The `DOMContentLoaded` event loads the saved data via `loadContent()` when the popup is opened, restoring your previous notes.

### File Export

The `saveButton` initiates a client-side download:

1.  The text is converted into a `Blob` object.
2.  A temporary downloadable URL is created via `URL.createObjectURL()`.
3.  A hidden link (`<a>` element) is created, assigned the URL and a date-stamped filename, and programmatically clicked to trigger the file download.

---

**Built for rapid note-taking.**
