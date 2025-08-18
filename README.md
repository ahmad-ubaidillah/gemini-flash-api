# Gemini Flash API

An Express.js API that leverages Google's Gemini 2.0 Flash model to generate text from prompts and analyze various media types including images, audio files, and documents.

## Features

- Generate text from text prompts
- Analyze and describe images
- Transcribe or analyze audio files
- Analyze document content

## Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)
- A Google Gemini API key

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/ahmad-ubaidillah/gemini-flash-api.git
cd gemini-flash-api
```

### Install Dependencies

```bash
npm install
```

### Environment Setup

Create a `.env` file in the root directory and add your Google Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

### Running the Application

```bash
node index.js
```

The server will start on port 3000. You should see the message: "Gemini app is running on port: 3000"

## API Endpoints

### 1. Generate Text from Prompt

**Endpoint:** `POST /generate-text`

**Request Body:**
```json
{
  "prompt": "Your text prompt here"
}
```

**Response:**
```json
{
  "output": "Generated text response from Gemini"
}
```

### 2. Generate Description from Image

**Endpoint:** `POST /generate-from-image`

**Request Format:** `multipart/form-data`

**Request Body:**
- `image`: The image file to analyze
- `prompt` (optional): Additional instructions for image analysis (default: "Describe this image")

**Response:**
```json
{
  "output": "Description of the image from Gemini"
}
```

### 3. Transcribe or Analyze Audio

**Endpoint:** `POST /generate-from-audio`

**Request Format:** `multipart/form-data`

**Request Body:**
- `audio`: The audio file to transcribe or analyze

**Response:**
```json
{
  "output": "Transcription or analysis of the audio from Gemini"
}
```

### 4. Analyze Document

**Endpoint:** `POST /generate-from-document`

**Request Format:** `multipart/form-data`

**Request Body:**
- `document`: The document file to analyze

**Response:**
```json
{
  "output": "Analysis of the document from Gemini"
}
```

## Testing the API

You can test the API using tools like curl, Postman, or any HTTP client.

### Example with curl

1. **Generate Text:**
```bash
curl -X POST http://localhost:3000/generate-text \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain quantum computing in simple terms"}'
```

2. **Analyze Image:**
```bash
curl -X POST http://localhost:3000/generate-from-image \
  -F "image=@path/to/your/image.jpg" \
  -F "prompt=Describe this image in detail"
```

3. **Analyze Audio:**
```bash
curl -X POST http://localhost:3000/generate-from-audio \
  -F "audio=@path/to/your/audio.mp3"
```

4. **Analyze Document:**
```bash
curl -X POST http://localhost:3000/generate-from-document \
  -F "document=@path/to/your/document.pdf"
```

## Project Structure

```
gemini-flash-api/
├── index.js          # Main application file
├── package.json      # Project dependencies and scripts
├── .env              # Environment variables (not in repo)
├── .gitignore        # Git ignore rules
└── uploads/          # Temporary directory for uploaded files
```

## Dependencies

- `@google/genai`: Google's Generative AI SDK
- `express`: Web framework for Node.js
- `multer`: Middleware for handling multipart/form-data
- `dotenv`: Loads environment variables from .env file

## Error Handling

All endpoints include proper error handling and will return a 500 status code with an error message if something goes wrong.

## License

This project is licensed under the ISC License.