# Data Steganography

A web application for hiding and retrieving secret messages within images and audio files using steganography techniques with encryption.

## Features

- 🔐 Hide secret text messages in images and audio files
- 🔍 Retrieve hidden messages from steganography files
- 🔒 Monoalphabetic substitution cipher for encryption
- ☁️ Cloud storage integration with Cloudinary
- 💾 MongoDB database for data persistence

## Tech Stack

**Frontend:**
- React + Vite
- Bootstrap & React-Bootstrap
- Axios for API calls

**Backend:**
- Flask (Python)
- MongoDB
- Cloudinary
- PIL (Pillow) for image processing
- Pydub for audio processing

## Prerequisites

- Python 3.12+
- Node.js 18+
- MongoDB running on `localhost:27017`
- Cloudinary account (free tier works)

## Setup Instructions

### 1. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On macOS/Linux:
source .venv/bin/activate
# On Windows:
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

Create a `.env` file in the `backend` directory:

```env
MONGO_URI=mongodb://localhost:27017/data_steganography
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### 2. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install
```

## Running the Application

### Start Backend Server

```bash
cd backend
source .venv/bin/activate  # Activate virtual environment
python app2.py
```

Backend will run on `http://127.0.0.1:5000`

### Start Frontend Development Server

```bash
cd frontend
npm run dev
```

Frontend will run on `http://localhost:5173` (or next available port)

## Usage

1. **Hide Secret Data**:
   - Click on "Hide Secret Data" section
   - Upload an image or audio file (WAV format for audio)
   - Enter your secret message
   - Click "HIDE DATA"
   - Download the steganography file from Cloudinary

2. **Retrieve Hidden Data**:
   - Click on "Retrieve Hidden Data" section
   - Upload the steganography file
   - Click "RETRIEVE DATA"
   - Your secret message will be displayed

## How It Works

1. **Encryption**: The secret message is encrypted using a monoalphabetic substitution cipher
2. **Embedding**: The encrypted message is hidden in the least significant bits of the image/audio data
3. **Storage**: The steganography file is uploaded to Cloudinary for cloud storage
4. **Retrieval**: The process is reversed to extract and decrypt the hidden message

## License

MIT License - feel free to use this project for learning and development purposes.

## Author

Created by Rishi Durgapal
