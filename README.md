# Inventory Management App

A lightweight, browser-based inventory tracker built with Next.js, Firebase, and TensorFlow.js object detection.

## Project Summary
This project helps users maintain an up-to-date household or small-office inventory without relying on spreadsheets or manual counting alone. It combines:
- **Manual inventory actions** (add/remove items quickly), and
- **Camera-assisted item detection** (capture from webcam and detect common object classes).

The result is an app where users can incrementally maintain stock counts while also using computer vision to speed up item entry.

## Problem the Project Solves
Traditional small-scale inventory tracking is often:
- **Manual and repetitive** (typing every item repeatedly),
- **Error-prone** (missed updates or wrong counts),
- **Not real-time** (data scattered in local notes/files).

This app addresses those pain points by storing inventory centrally in Firestore and allowing both manual updates and camera-based detection-driven updates.

## Approach / Solution Design
The app follows a simple client-driven workflow:

1. **Load current inventory** from Firestore on startup.
2. **Add items manually** via modal input or **remove items** with one-click decrement.
3. **Capture image from webcam** using browser media APIs.
4. **Run object detection** using COCO-SSD in TensorFlow.js.
5. **Map detected object classes** (e.g., `bottle`, `cup`) to inventory item names and increment counts.
6. **Persist updates** immediately to Firestore and refresh the on-screen list.

This provides fast interaction with immediate feedback while keeping data persistent across sessions.

## Tech Stack
- **Framework/UI**
  - Next.js 14 (App Router)
  - React 18
  - Material UI (MUI)
- **Backend Services**
  - Firebase Firestore (inventory persistence)
  - Firebase Storage (captured image upload)
- **Machine Learning / Vision**
  - TensorFlow.js
  - `@tensorflow-models/coco-ssd` (pre-trained object detection model)
- **Tooling**
  - ESLint + Next.js lint config

## Techniques Used
- **Client-side state management** with React hooks (`useState`, `useEffect`) for live UI updates.
- **Document-per-item modeling** in Firestore, where each item name is a document key and quantity is stored as a field.
- **Increment/decrement inventory logic** with conditional document creation/deletion.
- **Webcam capture pipeline** using `navigator.mediaDevices.getUserMedia` and canvas frame extraction.
- **In-browser inference** with COCO-SSD for object predictions without requiring a custom ML backend.
- **Event-driven component integration** via callback (`onCapture`) between camera and inventory modules.

## Why These Choices Work
- **Next.js + React** provide a fast path for a modern interactive web UI.
- **MUI** accelerates consistent, accessible UI construction.
- **Firestore** offers simple, real-time-friendly persistence without managing a custom server/database.
- **Firebase Storage** is a natural companion for storing capture artifacts.
- **TensorFlow.js + COCO-SSD** enables on-device/object detection directly in the browser, reducing backend complexity and allowing immediate results.

Together, these choices optimize for rapid development, low operational overhead, and smooth user interaction.

## Current Core Features
- View inventory list with quantities.
- Add new items from a modal form.
- Remove items and decrement quantity counts.
- Start/stop webcam stream.
- Capture frame and run object detection.
- Persist inventory data in Firestore.
- Upload captured images to Firebase Storage.

## Future Directions / Potential Improvements
- **Better detection-to-item mapping**
  - Add confidence thresholds and normalization/synonym mapping before writing to inventory.
- **Batch and edit workflows**
  - Confirm detected items before commit, and allow bulk add/remove operations.
- **Search, filter, and sort**
  - Improve usability for larger inventories.
- **Authentication and multi-user support**
  - Per-user inventories, shared lists, and access control.
- **Transaction-safe quantity updates**
  - Use Firestore transactions/increments for improved concurrency safety.
- **Inventory analytics**
  - Usage trends, low-stock alerts, restock recommendations.
- **Mobile-first UX**
  - Enhanced camera flow and responsive controls for phone use.
- **Testing and reliability**
  - Add unit/integration tests and stricter error handling (including camera/model edge cases).
- **Offline capabilities**
  - Cache inventory and queue updates for unstable connectivity.

## Local Development
1. Install dependencies:
   ```bash
   npm install
   ```
2. Run the app:
   ```bash
   npm run dev
   ```
3. Open `http://localhost:3000`.

## Notes
- You need a valid Firebase project configuration for Firestore/Storage usage.
- Camera features require browser camera permission.
