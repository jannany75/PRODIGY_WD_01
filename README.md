# 🚀 Interactive Navigation Menu

A modern and responsive navigation menu built using **HTML, CSS, and JavaScript**. This project demonstrates how to create a fixed navigation bar that remains visible while scrolling and dynamically changes its appearance based on user interaction.

## 📌 Project Overview

The Interactive Navigation Menu is designed to improve website navigation and user experience. The navigation bar remains fixed at the top of the page, features smooth hover animations, and changes its background color when the user scrolls down the page.

## ✨ Features

- 📍 Fixed navigation bar
- 🎨 Dynamic background color on scroll
- 🖱️ Interactive hover effects
- 🏷️ Logo integration
- ⚡ Smooth transitions and animations
- 📱 Responsive design
- 🧹 Clean and maintainable code structure

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

## 📂 Project Structure

```text
Interactive-Navigation-Menu/
│
├── index.html
├── style.css
├── script.js
└── logo.png
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/interactive-navigation-menu.git
```

### 2. Navigate to the Project Folder

```bash
cd interactive-navigation-menu
```

### 3. Add Your Logo

Place your logo image inside the project folder and name it:

```text
logo.png
```

### 4. Run the Project

Simply open:

```text
index.html
```

in your browser.

---

## 📸 Functionality

### Fixed Navigation

The navigation menu uses:

```css
position: fixed;
top: 0;
width: 100%;
```

to remain visible while scrolling.

### Scroll Detection

JavaScript listens for page scrolling and applies a new style:

```javascript
window.addEventListener("scroll", () => {
    if(window.scrollY > 50){
        navbar.classList.add("scrolled");
    } else {
        navbar.classList.remove("scrolled");
    }
});
```

### Hover Animation

Navigation links smoothly animate when hovered:

```css
.nav-links a:hover{
    background:white;
    color:#0077ff;
    transform:translateY(-3px);
}
```

## 🎯 Learning Objectives

By building this project, you will learn:

- HTML page structure
- CSS Flexbox layouts
- CSS transitions and animations
- JavaScript event handling
- DOM manipulation
- Responsive navigation design

## 🔮 Future Enhancements

- Hamburger menu for mobile devices
- Dark/Light theme switcher
- Active section highlighting
- Dropdown navigation menus
- Glassmorphism UI effects
- Accessibility improvements

## 📷 Preview

### Before Scrolling
- Transparent navigation bar
- White navigation links
- Logo displayed on the left

### After Scrolling
- Dark background
- Shadow effect
- Improved readability

### Hover Effect
- Background color transition
- Text color change
- Smooth upward animation

## 👨‍💻 Author

**Annany Jangid**  
B.Tech Computer Science Engineering  
Government Engineering College Ajmer (GECA)

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project helpful, consider starring the repository and sharing it with others!