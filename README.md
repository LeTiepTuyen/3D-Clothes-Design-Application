<div align="center">
  <br />
  <h1> 3D Clothes Design Web Application</h1>
  <p><strong>Design Your Own Clothes in an Interactive 3D Showroom</strong></p>
  <br />


  ![React](https://img.shields.io/badge/React-19.1.0-61DAFB?style=for-the-badge&logo=react&logoColor=white)
  ![Three.js](https://img.shields.io/badge/Three.js-0.177.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
  ![Vite](https://img.shields.io/badge/Vite-6.3.5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
  ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4.1.11-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
  ![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
  ![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

  <br />

  **Final Project - 3D Programming Course**  
  VN-UK Institute For Research and Executive Education (VNUK) - The University of Danang  
  Academic Year: 2025-2026

</div>

---

## 👥 Team Members

| Name | Student ID | Role |
|------|------------|------|
| **Lê Tiếp Tuyến** | 22020015 | Developer |
| **Mai Thiệu Tín** | 22020003 | Developer |


---

## 📋 Table of Contents

1. [🤖 Introduction](#-introduction)
2. [📹 Demo Video](#-demo-video)
3. [📸 Demo Screenshots](#-demo-screenshots)
4. [👥 Team Members](#-team-members)
5. [✨ Features](#-features)
6. [📁 Project Structure](#-project-structure)
7. [⚙️ Technology Stack](#️-technology-stack)
8. [🚀 Quick Start](#-quick-start)
9. [🔧 Environment Variables](#-environment-variables)
10. [📊 3D Models Supported](#-3d-models-supported)
11. [🛠️ API Documentation](#️-api-documentation)
12. [📧 Contact](#-contact)

---

## 🤖 Introduction

**3D Clothes Design Web Application** is an exotic 3D showroom that allows users to design their own clothes with custom images or AI-generated designs. This interactive platform combines the power of **Three.js** for stunning 3D visualization with **AI integration** for creative design generation.

Users can:
- Browse and customize **7 different clothing types** in real-time 3D
- Apply custom colors, logos, and textures to any clothing item
- Use **AI-powered image generation** to create unique designs
- Interact with 3D models through intuitive drag-to-rotate controls
- Download their customized designs

This project demonstrates the integration of modern web technologies including React Three Fiber, Valtio state management, and Framer Motion animations to create a seamless and engaging user experience.

---

## 📹 Demo Video

> **[🎬 Watch Full Demo Video on Google Drive](https://drive.google.com/file/d/1hJd6s3KSfou0X2Yul1sU5F0tatKG_C_9/view?usp=drive_link)**  
> *Click the link above to see the application in action*


---

## 📸 Demo Screenshots

<p align="center">
  <img src="demo/screenshot1.png" alt="Home Page" width="45%"/>
  <img src="demo/screenshot2.png" alt="3D Customizer" width="45%"/>
</p>

<p align="center">
  <img src="demo/screenshot3.png" alt="Color Picker" width="45%"/>
  <img src="demo/screenshot4.png" alt="AI Design Generation" width="45%"/>
</p>

*Screenshots showing: (Top-Left) Landing page with 3D preview, (Top-Right) Customizer interface, (Bottom-Left) Color picker tool, (Bottom-Right) AI-generated design applied to 3D model*



---


## ✨ Features

### 🎨 3D Customization
- **Multiple 3D Clothing Models**: Choose from 7 different clothing types (T-Shirt, Crop Top, Full Shirt, Hoodie, Pants, Trouser, Shoes)
- **Real-time Color Customization**: Apply any color to clothing items with instant 3D preview
- **Interactive 3D Rotation**: Drag-to-rotate functionality for viewing models from all angles
- **Smooth Camera Transitions**: Responsive camera positioning for desktop and mobile devices

### 🖼️ Design Tools
- **Logo Upload**: Upload custom images as logos to place on clothing
- **Full Texture Upload**: Apply complete texture patterns to entire clothing items
- **AI-Powered Design Generation**: Describe your design and let AI generate it for you
- **Decal Positioning**: Smart logo and texture placement on 3D models

### 🎭 User Experience
- **Glassmorphism UI Design**: Modern, elegant interface with blur effects
- **Framer Motion Animations**: Smooth page transitions and element animations
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Theme Adaptation**: UI colors adapt based on selected clothing color

### 💾 Export Options
- **Canvas Download**: Save your customized 3D design as an image file

---

## 📁 Project Structure

```
3D-Clothes-Design-Web-Application/
├── client/                          # Frontend React Application
│   ├── public/                      # Static assets & 3D model files (.glb)
│   ├── src/
│   │   ├── App.jsx                  # Main application component
│   │   ├── main.jsx                 # React entry point
│   │   ├── index.css                # Global styles & Tailwind utilities
│   │   │
│   │   ├── assets/                  # Static images and icons
│   │   │   ├── index.js             # Asset exports
│   │   │   └── icons/               # Clothing type icons
│   │   │
│   │   ├── canvas/                  # Three.js 3D Components
│   │   │   ├── index.jsx            # Canvas wrapper with scene setup
│   │   │   ├── Shirt.jsx            # T-Shirt 3D model component
│   │   │   ├── Hoodie.jsx           # Hoodie 3D model component
│   │   │   ├── Pants.jsx            # Pants 3D model component
│   │   │   ├── Trouser.jsx          # Trouser 3D model component
│   │   │   ├── Shoes.jsx            # Shoes 3D model component
│   │   │   ├── FullShirt.jsx        # Full shirt 3D model component
│   │   │   ├── WomenShirt.jsx       # Women's crop top component
│   │   │   ├── CameraRig.jsx        # Camera controls & positioning
│   │   │   ├── Backdrop.jsx         # Shadow & lighting setup
│   │   │   └── SceneBackground.jsx  # Background texture loader
│   │   │
│   │   ├── components/              # Reusable UI Components
│   │   │   ├── index.jsx            # Component exports
│   │   │   ├── AiPicker.jsx         # AI prompt input interface
│   │   │   ├── ColorPicker.jsx      # Color selection tool
│   │   │   ├── FilePicker.jsx       # File upload interface
│   │   │   ├── CustomButton.jsx     # Styled button component
│   │   │   └── Tab.jsx              # Tab navigation component
│   │   │
│   │   ├── config/                  # Configuration files
│   │   │   ├── config.js            # API endpoint configuration
│   │   │   ├── constants.js         # App constants & tab definitions
│   │   │   ├── helpers.js           # Utility functions
│   │   │   └── motion.js            # Framer Motion animation configs
│   │   │
│   │   ├── pages/                   # Page Components
│   │   │   ├── Home.jsx             # Landing page
│   │   │   └── Customizer.jsx       # Main customizer interface
│   │   │
│   │   └── store/                   # State Management
│   │       └── index.jsx            # Valtio proxy state store
│   │
│   ├── package.json                 # Frontend dependencies
│   ├── vite.config.js               # Vite configuration
│   └── tailwind.config.js           # Tailwind CSS configuration
│
├── server/                          # Backend Node.js Application
│   ├── index.js                     # Express server entry point
│   ├── package.json                 # Backend dependencies
│   └── routes/
│       └── dalle.routes.js          # AI image generation API routes
│
└── README.md                        # Project documentation
```

---

## ⚙️ Technology Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 19.1.0 | UI Framework |
| **Three.js** | 0.177.0 | 3D Graphics Library |
| **  r** | 9.1.2 | React renderer for Three.js |
| **React Three Drei** | 10.3.0 | Useful helpers for R3F |
| **Vite** | 6.3.5 | Build tool & dev server |
| **Tailwind CSS** | 4.1.11 | Utility-first CSS framework |
| **Framer Motion** | 12.19.1 | Animation library |
| **Valtio** | 2.1.5 | Proxy-based state management |
| **React Color** | 2.19.3 | Color picker component |
| **Maath** | 0.10.8 | Math utilities for Three.js |

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| **Node.js** | - | Runtime environment |
| **Express** | 5.1.0 | Web framework |
| **CORS** | 2.8.5 | Cross-origin resource sharing |
| **Dotenv** | 16.6.0 | Environment variables |
| **OpenAI** | 5.8.2 | AI image generation (optional) |
| **Replicate** | 1.0.1 | AI model API |
| **Cloudinary** | 2.7.0 | Image hosting service |
| **Mongoose** | 8.16.1 | MongoDB ODM |

---

## 🚀 Quick Start

### Prerequisites

Make sure you have the following installed:
- [Git](https://git-scm.com/) - Version control
- [Node.js](https://nodejs.org/) (v18 or higher) - JavaScript runtime
- [npm](https://www.npmjs.com/) - Package manager

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/your-username/3d-clothes-design.git
cd 3d-clothes-design
```

#### 2. Install Client Dependencies
```bash
cd client
npm install
```

#### 3. Install Server Dependencies
```bash
cd ../server
npm install
```

#### 4. Set Up Environment Variables

Create a `.env` file in the `server` directory:
```env
# Choose one of the following AI services:

# Option 1: OpenAI DALL-E (Currently Active)
OPENAI_API_KEY=your_openai_api_key_here

# Option 2: Unsplash API 
UNSPLASH_ACCESS_KEY=your_unsplash_access_key_here

# Option 3: HuggingFace
HF_API_KEY=your_huggingface_api_key_here
```

#### 5. Run the Application

**Start the Backend Server:**
```bash
cd server
npm start
```
Server will run on `http://localhost:8080`

**Start the Frontend Development Server:**
```bash
cd client
npm run dev
```
Client will run on `http://localhost:5173`

#### 6. Open in Browser
Navigate to [http://localhost:5173](http://localhost:5173) to view the application.

---

## 🔧 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `OPENAI_API_KEY` | OpenAI API key for DALL-E image generation | Optional |
| `UNSPLASH_ACCESS_KEY` | Unsplash API key for image search | Optional |
| `HF_API_KEY` | HuggingFace API key for Stable Diffusion | Optional |

> **Note:** The server currently uses Unsplash API for image generation. You can switch to OpenAI or HuggingFace by uncommenting the respective code in `server/routes/dalle.routes.js`

---

## 📊 3D Models Supported

| Model | File | Description |
|-------|------|-------------|
| 👕 **T-Shirt** | `shirt_baked.glb` | Classic men's t-shirt |
| 👚 **Crop Top** | `womens_shirt.glb` | Women's crop top |
| 👔 **Full Shirt** | `full_shirt.glb` | Long sleeve shirt |
| 🧥 **Hoodie** | `full_hoodie.glb` | Hooded sweatshirt with zipper |
| 🩳 **Pants** | `pants.glb` | Short pants |
| 👖 **Trouser** | `trouser.glb` | Full length trousers |
| 👟 **Shoes** | `sport_shoes.glb` | Sport shoes |

---

## 🛠️ API Documentation

### Base URL
- **Development:** `http://localhost:8080`
- **Production:** `https://threed-showcase-webservice.onrender.com`

### Endpoints


#### Generate Image from Prompt
```
POST /api/v1/dalle
```
Request Body:
```json
{
  "prompt": "A beautiful sunset pattern"
}
```
Response:
```json
{
  "image": "base64_encoded_image_data"
}
```

---

## 🎮 Usage Guide

1. **Landing Page**: Click "Customize It" to enter the 3D customizer
2. **Select Clothing**: Use the right sidebar to choose different clothing types
3. **Change Color**: Click the color swatch icon and pick your desired color
4. **Upload Logo**: Click the file icon to upload a custom logo image
5. **AI Design**: Click the AI icon, describe your design, and generate
6. **Apply Design**: Choose "Logo" for small decal or "Full" for complete texture
7. **Interact**: Drag on the 3D model to rotate and view from different angles
8. **Go Back**: Click "Go Back" button to return to the landing page

---

## 📧 Contact

For questions, suggestions, or collaboration opportunities:

| Team Member | Email | GitHub |
|-------------|-------|--------|
| **Lê Tiếp Tuyến** | [tuyentieple@gmail.com](mailto:tuyentieple@gmail.com) | [GitHub Profile](https://github.com/LeTiepTuyen) |
| **Mai Thiệu Tín** | [maithieutin13@gmail.com](mailto:maithieutin13@gmail.com) | [GitHub Profile](https://github.com/WilliamSimon13) |

---

## 📄 License

This project is developed for educational purposes as part of the 3D Programming course at VNUK - The University of Danang.

---

<div align="center">
  <br />
  <p><strong>Built with ❤️ by Lê Tiếp Tuyến & Mai Thiệu Tín</strong></p>
  <p><em>VN-UK Institute For Research and Executive Education (VNUK) - The University of Danang</em></p>
  <p><em>3D Programming Course - Academic Year 2025-2026</em></p>
  <br />
</div>
