Smart Clipboard Extension

A Chrome extension that allows users to store and manage clipboard content separately for each website. It provides a simple interface to save, view, and reuse text snippets based on the active domain.

Features
* Website-specific clipboard storage
  Stores and retrieves text snippets uniquely for each domain
* Add custom clips
  Users can manually add and save text content
* Dashboard view
  Displays all saved websites and allows switching between them
* Quick copy
  Clicking a saved clip copies it to the clipboard instantly
* Clean user interface
  Minimal, dark-themed layout for better usability

How It Works
The extension detects the current active tab’s domain and uses `chrome.storage.local` to store clipboard data. When opened, it displays clips associated with that domain. Users can also view and access clips from other saved websites through the dashboard.

Project Structure

smart-clipboard/
│
├── manifest.json
├── popup.html
├── popup.js
├── styles.css
└── icons/ (optional)

Installation

1. Open Chrome and navigate to:

   ```
   chrome://extensions/
   ```

2. Enable Developer Mode (top right)

3. Click "Load unpacked"

4. Select the project folder:

   ```
   smart-clipboard/
   ```

5. Pin the extension from the toolbar for easy access

Usage

1. Open any website (e.g., google.com)
2. Click the extension icon
3. Add a new clip using "Add Clip"
4. Click any saved clip to copy it
5. Use the menu button to view all saved websites

Limitations

* Does not work on Chrome internal pages such as `chrome://extensions`
* Clipboard pasting must be done manually
* Automatic clipboard detection is not implemented

Future Improvements

* Add delete and edit functionality for clips
* Implement search within clips
* Allow pinning of frequently used clips
* Enable automatic clipboard detection
* Add theme customization options
* Support syncing across devices

Use Cases

* Saving code snippets for coding platforms
* Storing email templates
* Reusing frequently entered form data
* Maintaining notes specific to websites

Tech Stack

* HTML
* CSS
* JavaScript
* Chrome Extension APIs (Manifest V3)
