# 🏥 RenalAI - Kidney Stone Detection System

A comprehensive AI-powered web application for automated kidney stone detection using YOLOv8 custom models. This system provides medical professionals and researchers with an intuitive interface for analyzing kidney scans and generating detailed diagnostic reports.

## 🌟 Features

### 🤖 AI-Powered Detection
- **Custom YOLOv8 Models**: Three trained models (epoch10.pt, epoch15.pt, epoch20.pt) for optimal accuracy
- **Multi-Model Testing**: Automatic fallback system testing multiple models for best results
- **Image Preprocessing**: Automatic grayscale conversion and 550x550 standardization
- **Confidence Scoring**: AI confidence levels for each detection

### 📊 Comprehensive Analysis
- **Stone Detection**: Accurate identification and counting of kidney stones
- **Size Estimation**: Automated size calculation in millimeters
- **Location Mapping**: Anatomical location determination (Upper/Middle/Lower Pole)
- **Risk Assessment**: Three-tier risk classification (High/Medium/Low)

### 📱 User-Friendly Interface
- **Responsive Design**: Mobile-first, works on all devices
- **Real-time Validation**: Form validation with instant feedback
- **Interactive Results**: Detailed analysis with annotated images
- **Professional UI**: Medical-grade interface design

### 📄 Professional Reporting
- **PDF Generation**: Comprehensive medical reports
- **Patient Information**: Secure patient data handling
- **Annotated Images**: Visual detection results with bounding boxes
- **Medical Disclaimer**: Proper medical disclaimers and guidelines

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v16 or higher)
- **Python** (v3.8 or higher)
- **npm** or **yarn**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/kidney-stone-detection.git
   cd kidney-stone-detection
   ```

2. **Set up the Frontend (React)**
   ```bash
   cd client
   npm install
   npm run dev
   ```

3. **Set up the Backend (Flask)**
   ```bash
   cd server
   pip install -r requirements.txt
   python app.py
   ```

4. **Access the Application**
   - Frontend: `http://localhost:5173`
   - Backend API: `http://localhost:5000`

## 📁 Project Structure

```
kidney-stone-detection/
│
├── client/                     # React Frontend
│   ├── src/
│   │   ├── components/         # Reusable components
│   │   │   ├── Header.jsx
│   │   │   └── Footer.jsx
│   │   ├── Pages/              # Page components
│   │   │   ├── UserInputForm.jsx
│   │   │   ├── Results.jsx
│   │   │   └── GetStarted.jsx
│   │   ├── utils/              # Utility functions
│   │   │   └── axiosInstance.js
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
│
├── server/                     # Flask Backend
│   ├── app.py                  # Main Flask application
│   ├── requirements.txt        # Python dependencies
│   ├── runs/                   # YOLOv8 model weights
│   │   └── train/
│   │       └── test_training/
│   │           └── weights/
│   │               ├── epoch10.pt
│   │               ├── epoch15.pt
│   │               └── epoch20.pt
│   └── utils/                  # Backend utilities
│
└── README.md
```

## 🔧 Technology Stack

### Frontend
- **React 19.1.1** - Modern UI framework
- **Vite 7.1.6** - Fast build tool and dev server
- **Tailwind CSS 4.1.13** - Utility-first CSS framework
- **React Router DOM** - Client-side routing
- **React Hot Toast** - Notification system
- **jsPDF** - PDF generation
- **html2canvas** - Canvas utilities
- **Axios** - HTTP client

### Backend
- **Flask** - Python web framework
- **YOLOv8 (Ultralytics)** - Object detection models
- **OpenCV** - Image processing
- **PIL (Pillow)** - Image manipulation
- **NumPy** - Numerical computations
- **Flask-CORS** - Cross-origin resource sharing

### AI/ML
- **Custom YOLOv8 Models** - Trained specifically for kidney stone detection
- **Multi-model Architecture** - Ensemble approach for better accuracy
- **Image Preprocessing Pipeline** - Standardized input processing

## 📋 Usage Guide

### 1. Upload Image
- Support for JPG, JPEG, PNG formats
- Maximum file size: 10MB
- Recommended: High-resolution kidney scans (ultrasound, CT, X-ray)

### 2. Enter Patient Information
- Patient name (2-50 characters)
- Age (1-120 years)
- Gender selection

### 3. AI Analysis
- Automatic image preprocessing
- Multi-model detection pipeline
- Real-time processing feedback

### 4. Review Results
- Total stones detected
- Individual stone details (size, location, risk level)
- Annotated scan with highlighted detections
- Confidence scores and risk assessment

### 5. Generate Report
- Professional PDF report generation
- Patient information summary
- Detailed analysis results
- Medical disclaimers

## 🔒 Security & Privacy

- **No Data Storage**: Patient information is not permanently stored
- **Secure Processing**: All data processed in-memory only
- **CORS Protection**: Proper cross-origin resource sharing
- **Input Validation**: Comprehensive form and file validation
- **Medical Compliance**: Appropriate disclaimers and warnings

## 🚀 Deployment

### Frontend (Vercel/Netlify)
```bash
cd client
npm run build
# Deploy dist/ folder
```

### Backend (Render/Heroku)
```bash
cd server
# Ensure requirements.txt is up to date
pip freeze > requirements.txt
# Deploy with Python runtime
```

### Environment Variables
```bash
# Backend
FLASK_ENV=production
CORS_ORIGINS=https://your-frontend-domain.com

# Frontend
VITE_API_URL=https://your-backend-domain.com
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Medical Disclaimer

**IMPORTANT**: This AI-powered kidney stone detection system is designed for informational and research purposes only. It should **NOT** replace professional medical diagnosis, consultation, or treatment. Always consult with qualified healthcare professionals for proper medical evaluation and treatment planning.

## 📞 Support

For support, email your-email@domain.com or create an issue in this repository.

## 🙏 Acknowledgments

- YOLOv8 by Ultralytics for the base object detection framework
- Medical imaging community for datasets and research
- Open source contributors and maintainers

---

**Built with ❤️ for advancing medical AI technology**