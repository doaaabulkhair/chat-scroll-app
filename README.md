Flutter Chat App with Gemini API – Fixed advanced auto-scroll UX issues in streaming chat. Production-level scroll behavior matching reference implementation.


#  Chat Auto-Scroll Challenge

![Flutter](https://img.shields.io/badge/Flutter-Framework-blue)
![Dart](https://img.shields.io/badge/Dart-Language-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

##  Overview

This project is a Flutter-based AI chat application integrated with the Gemini API.

The main focus is solving **real-world chat UX issues**, specifically **auto-scroll behavior during streaming responses**, and matching production-level behavior similar to modern chat applications.

🔗 Reference Demo:  
https://iman-admin.github.io/chat-scroll-demo/

---

##  Problem Statement

The original implementation suffered from inconsistent and broken scroll behavior during AI streaming:

- Messages were not always visible
- Auto-scroll interfered with user interaction
- Scroll state was not preserved correctly
- UX did not match modern chat applications

The goal was to implement a **production-level scroll system** that balances automation and user control.

---

##  Issues Identified & Solutions

### 1. Basic Auto-Scroll Failure
**Problem:**  
Streaming messages did not automatically follow the viewport.

**Solution:**  
Implemented controlled auto-scroll using `ScrollController` with post-frame callbacks to ensure smooth updates during streaming.

---

### 2. Scroll Interruption During User Interaction
**Problem:**  
Auto-scroll disrupted manual user scrolling.

**Solution:**  
Auto-scroll is disabled when user scrolls upward. A floating "scroll to bottom" button is provided for manual recovery.

---

### 3. Sending Messages While Scrolled Up
**Problem:**  
New messages appeared off-screen when user was not at bottom.

**Solution:**  
Auto-scroll state resets on new message send to ensure visibility of latest chat updates.

---

### 4. Auto-Scroll Not Resuming
**Problem:**  
Auto-scroll remained disabled permanently after user interaction.

**Solution:**  
Auto-scroll automatically reactivates when user returns near the bottom threshold.

---

##  Key Improvements

- Production-level chat UX behavior
- Intelligent scroll state management
- Seamless streaming experience
- No conflict between user scroll and system scroll
- Matches reference implementation exactly
- Smooth performance during continuous updates

---

##  Deployment

 Live Demo:  
https://your-deployed-url.com

---

##  Screen Recordings

 All recordings (4 scenarios) are available here:

 Google Drive Folder:  
https://drive.google.com/drive/folders/1vIXhQ9OVtn2q3YT88A5I7YajjDYbQCCZ?usp=sharing

###  Scenarios Included:
- Scenario 1 — Basic Auto-Scroll  
- Scenario 2 — Pause on Manual Scroll  
- Scenario 3 — Send While Scrolled Up  
- Scenario 4 — Resume Auto-Scroll After Scroll Down  

---

##  Evaluation Criteria

✔ Works correctly per scenario  
✔ No regressions across states  
✔ Matches reference behavior  
✔ Smooth streaming UX  
✔ Clean architecture & separation of logic  

---

##  Tech Stack

- Flutter  
- Dart  
- Gemini API  
- ScrollController (custom UX system)

---

##  Summary

This project demonstrates a **production-ready chat UX implementation**, focusing on advanced scroll state handling during streaming responses.

It ensures a balance between:

- Automation (auto-scroll)
- User control (manual scroll)

Without conflicts or UX glitches.