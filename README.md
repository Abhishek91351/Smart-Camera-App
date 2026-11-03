# Smart Camera for Object Recognition

A web-based AI-powered camera application that uses a webcam to capture images, recognize objects, and provide useful descriptions. It combines AI-based image understanding with text-to-speech functionality to create an interactive experience.

## Features

- **Live Camera Access:** Capture images using the device webcam.
- **Object Recognition:** Analyze captured images using AI APIs.
- **AI-Powered Descriptions:** Generate information about detected objects.
- **Text-to-Speech:** Convert AI-generated descriptions into audio.
- **Interactive Interface:** Simple and user-friendly React interface.
- **Real-Time Interaction:** Capture, analyze, and listen to object descriptions.

## Tech Stack

- React.js
- Vite
- JavaScript
- HTML5 & CSS3
- Gemini API
- Web Camera API
- Text-to-Speech API

## Project Structure

```text
Smart-Camera-App/
├── public/
├── src/
│   ├── components/
│   ├── App.jsx
│   ├── main.jsx
│   └── ...
├── index.html
├── package.json
└── vite.config.js
```

*Update the structure to match your actual project files.*

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Smart-Camera-App
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
VITE_GEMINI_API_KEY=your_gemini_api_key
```

Keep your API key private and do not commit your `.env` file.

### 4. Run the Application

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## How It Works

1. Open the application and allow webcam access.
2. Capture an image using the camera.
3. Send the captured image to the AI API for analysis.
4. Display the generated object description.
5. Use text-to-speech to listen to the description.

## Future Enhancements

- Improve real-time object detection.
- Support multiple object recognition.
- Add multilingual voice descriptions.
- Improve camera performance and accessibility.
- Add image history and saved results.

## Author

**Abhishek Yadav**

- GitHub: [Abhishek91351](https://github.com/Abhishek91351)
