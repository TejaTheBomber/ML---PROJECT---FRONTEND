# Skin Disease Prediction Frontend

A modern, responsive web frontend for skin disease prediction using machine learning. This frontend connects to a backend API to analyze skin images and provide disease predictions.

## Features

- **Modern UI**: Clean, responsive design with Bootstrap 5
- **Image Upload**: Drag-and-drop or click to upload skin images
- **Real-time Prediction**: Instant AI-powered disease detection
- **Confidence Scoring**: Visual confidence indicators for predictions
- **Backend Integration**: Configurable API endpoint for backend connection
- **Mobile Friendly**: Responsive design for all devices
- **Privacy Focused**: Images processed securely without external storage

## Supported Skin Conditions

- Eczema
- Melanoma
- Basal Cell Carcinoma
- Benign Keratosis
- Normal Skin
- Psoriasis
- Seborrheic Keratosis
- Vitiligo
- Rash
- Acne
- Wart
- Mole
- Dermatitis
- Rosacea
- Fungal Infection

## Setup Instructions

### 1. Clone or Download
```bash
# If you have the files, place them in a directory
mkdir skin-disease-frontend
cd skin-disease-frontend
```

### 2. File Structure
```
skin-disease-frontend/
├── index.html          # Main prediction page
├── home.html           # Home/landing page
└── README.md          # This file
```

### 3. Backend Configuration
1. Open `home.html` or `index.html` in a web browser
2. Enter your backend API URL in the "Backend API URL" field
   - Example: `http://localhost:5000` (if running locally)
   - Or your deployed backend URL
3. The URL will be saved automatically for future use

### 4. Start Using
1. Navigate to the prediction page (`index.html`)
2. Upload a skin image (JPG, PNG, JPEG)
3. Wait for the AI analysis
4. View the prediction results with confidence score

## Backend Requirements

Your backend API should:
- Accept POST requests to `/predict` endpoint
- Accept form-data with an `image` field
- Return JSON response in this format:
```json
{
  "success": true,
  "disease": "Eczema",
  "confidence": 85.7
}
```

## Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+

## Security Notice

⚠️ **Important**: This system is for educational purposes only. Always consult healthcare professionals for medical diagnosis and treatment.

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Bootstrap 5.3.0
- Font Awesome 6.0.0

## License

This project is open source and available under the MIT License.
