# 🎵 YouTube Playlist Tracker

<div align="center">
  <img src="playlist-icon.png" alt="YouTube Playlist Tracker Logo" width="128" height="128">
  
  <h3>Chrome extension that helps you track and resume your YouTube playlist progress.</h3>
  
  [![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-blue?logo=googlechrome&logoColor=white)](https://github.com/AldyRevigustian/YouTube-Playlist-Tracker)
  [![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow?logo=javascript&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
  [![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
  [![Manifest V3](https://img.shields.io/badge/Manifest-V3-green?logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/mv3/)
</div>

---

YouTube Playlist Tracker is a Chrome extension designed to help you keep track of your progress when watching YouTube playlists. Whether you're following educational content, music playlists, or any series of videos, this extension ensures you never lose your place again.

The extension automatically saves your current video position in any playlist and provides a clean, intuitive interface to manage and monitor your watching progress with visual indicators and completion percentages.

<!-- Add GIF demonstration here -->
![Demo GIF](Demo/Tutorial.gif)
*Demo showing how the extension tracks playlist progress*


## ✨ Features

- 🎯 **Smart Progress Tracking** - Automatically tracks your current position in any YouTube playlist
- 📊 **Visual Progress Bar** - See your completion percentage at a glance
- 🖼️ **Playlist Thumbnails** - Beautiful thumbnail previews of your tracked playlists
- 💾 **Auto-Save Progress** - Your progress is automatically saved and synced
- 🔄 **Resume Playback** - Easily continue from where you left off
- 🔒 **Privacy Focused** - All data stored locally in your browser


## 🚀 Quick Start

### Installation

#### Manual Installation (Developer Mode)

1. **Download the Extension**
   ```bash
   git clone https://github.com/AldyRevigustian/YouTube-Playlist-Tracker.git
   ```
   Or download as ZIP and extract to your desired folder.

2. **Open Chrome Extensions Page**
   - Open Google Chrome
   - Navigate to `chrome://extensions/`
   - Or go to `Menu` → `More Tools` → `Extensions`

3. **Enable Developer Mode**
   - Toggle the "Developer mode" switch in the top-right corner

4. **Load the Extension**
   - Click "Load unpacked" button
   - Select the folder containing the extension files
   - The extension should now appear in your extensions list

5. **Pin the Extension** (Optional)
   - Click the puzzle icon (🧩) in the Chrome toolbar
   - Find "YouTube Playlist Tracker" and click the pin icon to keep it visible

### How to Use

#### Step 1: Access the Extension
- Click on the YouTube Playlist Tracker icon in your Chrome toolbar
- The extension popup will open showing the "Add Playlist" interface

#### Step 2: Add Your Playlist
1. **Enter Playlist Name**: Type a custom name for easy identification
2. **Enter Playlist Link**: Paste the YouTube playlist URL or playlist ID
   - Full URL: `https://www.youtube.com/playlist?list=PLAkLbM4_OoDmydl_CkdUfkFQOry5lprn`
   - Playlist ID only: `PLAkLbM4_OoDmydl_CkdUfkFQOry5lprn`
3. **Click "Add"**: The extension will save your playlist

#### Step 3: Automatic Tracking
- The extension will automatically detect when you're watching videos from your tracked playlists
- Your progress will be saved in real-time as you watch
- Use the extension popup to see your current progress and resume watching

#### Step 4: Monitor Progress
- Click the extension icon to view your playlist progress
- See completion percentage and thumbnail preview
- Click "Reset" if you want to start tracking from the beginning


## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request