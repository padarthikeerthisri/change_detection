# Change Detection Frontend

A Next.js frontend application for the Change Detection project, built with TypeScript and deployed on Vercel.

## 🌐 Live Demo

Visit the live application: [https://change-detection-frontend.vercel.app/](https://change-detection-frontend.vercel.app/)

## 📋 Overview

This frontend provides an intuitive user interface for the Change Detection system. It enables users to upload images, process change detection algorithms, and visualize results through a modern web interface.

## 🛠 Technologies Used

- *Next.js* - React framework for production
- *TypeScript* - Strongly typed JavaScript
- *PostCSS* - CSS processing with modern features
- *Vercel* - Cloud platform for deployment

## 📁 Project Structure


├── app/                    # Next.js app directory (pages & components)
├── public/                 # Static assets (images, icons, etc.)
├── .gitignore             # Git ignore file
├── next.config.ts         # Next.js configuration
├── package.json           # Project dependencies and scripts
├── package-lock.json      # Dependency lock file
├── postcss.config.mjs     # PostCSS configuration
├── README.md              # Project documentation
└── tsconfig.json          # TypeScript configuration


## 🚀 Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. *Clone the repository*
   bash
   git clone https://github.com/padarthikeerthisri/change_detection.git
   cd change_detection
   

2. *Install dependencies*
   bash
   npm install
   

3. *Run the development server*
   bash
   npm run dev
   

4. *Open your browser*
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 📦 Available Scripts

- npm run dev - Start development server
- npm run build - Build for production
- npm start - Start production server
- npm run lint - Run ESLint

## 🌐 Deployment

This project is automatically deployed on [Vercel](https://vercel.com/). Every push to the main branch triggers a new deployment.

### Manual Deployment

To deploy manually:

1. Install Vercel CLI: npm i -g vercel
2. Run: vercel
3. Follow the prompts

## 🔧 Environment Variables

If your application requires environment variables, create a .env.local file in the root directory:

env
NEXT_PUBLIC_API_URL=your_backend_api_url


## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (git checkout -b feature/AmazingFeature)
3. Commit your changes (git commit -m 'Add some AmazingFeature')
4. Push to the branch (git push origin feature/AmazingFeature)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

For questions or support, please open an issue in the GitHub repository.

---

*Repository:* [https://github.com/padarthikeerthisri/change_detection](https://github.com/padarthikeerthisri/change_detection)
