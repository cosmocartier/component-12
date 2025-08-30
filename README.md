# CodegridPRO Scroll Animation Component

A sophisticated scroll-triggered animation component that creates an engaging visual experience for the CodegridPRO landing page. This component features a complex multi-phase animation where icons transform from a bottom bar into individual elements integrated with text content.

## 🎯 Features

### Core Animation Sequence
- **Multi-phase scroll-triggered animations** with smooth transitions
- **Icon transformation**: 5 icons evolve from a unified bottom bar to individual text-integrated elements
- **Dynamic text reveal**: Text segments fade in with randomized order
- **Background color transitions**: Seamless color changes during animation phases
- **Responsive design**: Optimized for both desktop and mobile devices

### Animation Phases
1. **Phase 1 (0-30%)**: Icons move upward with staggered timing
2. **Phase 2 (30-60%)**: Icons scale up and center, background transitions
3. **Phase 3 (60-75%)**: Icons fade out, duplicates fly to text positions
4. **Phase 4 (75%+)**: Text segments fade in with randomized order

### Technical Features
- **Smooth scrolling** with Lenis for enhanced performance
- **GSAP animations** with ScrollTrigger for precise control
- **Responsive breakpoints** for mobile optimization
- **Modern CSS** with custom properties and advanced layouts
- **Performance optimized** with will-change properties

## 🛠️ Tech Stack

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with responsive design
- **JavaScript (ES6+)**: Animation logic and scroll handling
- **GSAP (GreenSock)**: Professional animation library
- **Lenis**: Smooth scrolling library
- **Vite**: Fast development server and build tool
- **Host Grotesk**: Custom font family

## 📦 Dependencies

```json
{
  "gsap": "^3.13.0",
  "lenis": "^1.3.4",
  "vite": "^7.0.0"
}
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Local Development

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd component-12
   
   # Or simply navigate to the project directory
   cd component-12
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open in browser**
   - The development server will start on `http://localhost:5173`
   - Open this URL in your browser to view the component

### Production Build

1. **Build for production**
   ```bash
   npm run build
   # or
   yarn build
   ```

2. **Preview production build**
   ```bash
   npm run preview
   # or
   yarn preview
   ```

## 📁 Project Structure

```
component-12/
├── index.html              # Main HTML file
├── styles.css              # CSS styles and animations
├── script.js               # JavaScript animation logic
├── package.json            # Project dependencies and scripts
├── package-lock.json       # Locked dependency versions
└── public/                 # Static assets
    ├── icon_1.png          # Animation icon 1
    ├── icon_2.png          # Animation icon 2
    ├── icon_3.png          # Animation icon 3
    ├── icon_4.png          # Animation icon 4
    └── icon_5.png          # Animation icon 5
```

## 🎨 Customization

### Modifying Icons
- Replace the PNG files in the `public/` directory
- Maintain the same filenames or update the HTML accordingly
- Recommended size: 60x60px for desktop, 30x30px for mobile

### Adjusting Animation Timing
- Modify the progress thresholds in `script.js`:
  - Phase 1: `progress <= 0.3`
  - Phase 2: `progress <= 0.6`
  - Phase 3: `progress <= 0.75`
  - Phase 4: `progress > 0.75`

### Changing Colors
- Update CSS custom properties in `styles.css`:
  - Background: `#141414` (dark) and `#e3e3db` (light)
  - Text color: `#e3e3db` (light text on dark background)

### Responsive Breakpoints
- Mobile breakpoint: `1000px`
- Adjust font sizes and spacing in the CSS media queries

## 🌐 Deployment

### Static Hosting (Netlify, Vercel, GitHub Pages)

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy the `dist/` folder**
   - Upload the contents of the `dist/` directory to your hosting service
   - Configure your hosting service to serve `index.html` as the default file

### Traditional Web Server

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Upload files**
   - Upload the entire `dist/` folder to your web server
   - Ensure the server is configured to serve static files

### Docker Deployment

1. **Create a Dockerfile**
   ```dockerfile
   FROM nginx:alpine
   COPY dist/ /usr/share/nginx/html/
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

2. **Build and run**
   ```bash
   docker build -t scroll-animation .
   docker run -p 80:80 scroll-animation
   ```

## 🔧 Development Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
```

## 📱 Browser Support

- **Modern browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **Mobile browsers**: iOS Safari, Chrome Mobile
- **Requires**: ES6+ support for JavaScript modules

## 🎯 Performance Considerations

- **Optimized animations**: Uses `will-change` CSS property for GPU acceleration
- **Smooth scrolling**: Lenis library provides 60fps scrolling
- **Efficient rendering**: GSAP optimizations for smooth animations
- **Responsive images**: Icons are optimized for different screen sizes

## 🐛 Troubleshooting

### Common Issues

1. **Animations not working**
   - Ensure all dependencies are installed: `npm install`
   - Check browser console for JavaScript errors
   - Verify GSAP and Lenis are properly imported

2. **Icons not displaying**
   - Check that icon files exist in the `public/` directory
   - Verify file paths in HTML are correct
   - Ensure server is serving static files properly

3. **Scroll not working**
   - Check if Lenis is properly initialized
   - Verify ScrollTrigger plugin is registered
   - Ensure no CSS is preventing scrolling

### Development Tips

- Use browser dev tools to inspect animation elements
- Monitor scroll progress in the browser console
- Test on different screen sizes for responsive behavior
- Use the browser's performance tab to monitor animation performance

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Check the troubleshooting section above
- Review the code comments for implementation details
- Ensure all dependencies are up to date

---

**Note**: This component is designed to be integrated into larger web applications. The animation sequence is specifically tailored for the CodegridPRO branding and messaging.
