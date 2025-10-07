# slider
 Project Overview:
This is a frontend-only Dynamic Image Slider built using HTML, CSS, and JavaScript. It allows users to view a rotating set of images with smooth transitions and optional navigation controls. The slider is lightweight, responsive, and ideal for portfolios, galleries, or landing pages. Images are loaded dynamically from a JSON file for easy customization.
  Features:
•	 Load images dynamically from images.json
•	 Auto-slide with configurable interval
•	 Manual navigation (Next/Previous buttons)
•	 Responsive design for all screen sizes
•	 Lightweight and easy to deploy
 



Folder Structure:
dynamic-image-slider/ 
├── index.html — Main page with image slider 
├── script.js — JavaScript logic for slider functionality 
├── style.css — Styling for slider layout and transitions 
├── images/ — Folder containing image files 
│       ├── img1.jpg 
│       ├── img2.jpg 
│       └── ... 
├── images.json — JSON file listing image paths 
Setup Guide (Run Locally):
This is a frontend-only project — no backend or Node.js required.
Steps:
1.	Clone the repository
git clone https://github.com/username/dynamic-image-slider.git cd dynamic-image-slider 
2.	Open the project in your browser
o	Double-click index.html
o	Or use Live Server extension in VS Code for smoother development
3.	Ensure your images.json file correctly references the image paths inside the images/ folder. Example:
[ "images/img1.jpg", "images/img2.jpg", "images/img3.jpg" ] 
4.	Verify that all images are loading correctly and transitions are smooth.
Deployment on Netlify:
1.	Go to Netlify
2.	Log in to your account
3.	Click Add new site → Deploy manually
4.	Drag and drop the entire project folder (dynamic-image-slider)
5.	Netlify will provide a live link to access your slider

Future Enhancements:
•	Add thumbnail previews or pagination
•	Include fade/slide transition options
•	Enable swipe gestures for mobile
•	Integrate with backend for dynamic image sourcing
project description
The Dynamic Image Slider is a web-based project that displays a series of images in an interactive carousel format using HTML, CSS, and JavaScript. It features smooth slide transitions, responsive design, and navigation buttons that allow users to move between images. The slider is built with a modular structure, where images are stored in a dedicated folder and referenced dynamically, making it easy to update or expand. All styling and interactivity are embedded directly into the HTML file, allowing the project to run independently without external dependencies. This makes it ideal for showcasing portfolios, product galleries, or team profiles in a clean and user-friendly way.
