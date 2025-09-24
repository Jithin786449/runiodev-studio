# RUNIODEV Studio - Complete GitHub Repository

🎨 **Professional AI-Powered Creative Studio Platform**

A stunning, modern web interface for AI content generation with beautiful animations, responsive design, and webhook integration ready for Railway deployment.

## 🌟 Live Demo

![RUNIODEV Studio](https://img.shields.io/badge/Status-Live-success)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 🚀 Features

### ✨ **Amazing Homepage**
- **Hero Section** with animated background particles
- **Gradient Text Animations** and smooth transitions  
- **Floating Orbs** and particle systems
- **Responsive Navigation** with scroll effects
- **Statistics Section** with animated counters
- **Professional Typography** with Inter font

### 🎯 **AI Services**
- **🎨 AI Image Generation** - Create stunning visuals
- **🎬 AI Video Creation** - Professional video generation
- **👤 Avatar Studio** - Lifelike avatar creation
- **⚡ Workflow Automation** - Automated content workflows

### 🎨 **Design Features**
- **Otherlife-Inspired** modern design
- **Purple/Pink Gradient** theme
- **Glassmorphism Effects** with backdrop blur
- **Smooth Animations** and micro-interactions
- **Mobile-First** responsive design
- **Professional Forms** with validation

### ⚡ **Technical Features**
- **Express.js Server** for Railway deployment
- **Webhook Integration** with n8n
- **Form Validation** and error handling  
- **Loading States** and success feedback
- **CORS Support** and security headers
- **Health Check** endpoint

## 📁 Repository Structure

```
runiodev-studio/
├── index.html                    # Stunning homepage with animations
├── server.js                     # Express server for Railway
├── package.json                  # Dependencies and scripts
├── pages/
│   ├── image-generation.html     # AI Image Generation form
│   ├── video-generation.html     # AI Video Creation form
│   ├── avatar-generation.html    # Avatar Studio form
│   └── workflow-automation.html  # Workflow Automation form
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── docs/
│   └── API.md                    # API documentation
└── README.md                     # This file
```

## 🔥 Quick Deploy

### One-Click Railway Deploy
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/template/runiodev-studio)

### Manual Installation

1. **Clone Repository**
```bash
git clone https://github.com/runiodev/studio.git
cd runiodev-studio
```

2. **Install Dependencies**
```bash
npm install
```

3. **Start Server**
```bash
npm start
```

4. **Visit Application**
```
http://localhost:3000
```

## 🔗 Webhook Endpoints

The forms submit data to your n8n webhooks:

```
🎨 Image Generation:    https://agent.runiodev.cloud/webhook/image-generation
🎬 Video Generation:    https://agent.runiodev.cloud/webhook/video-generation  
👤 Avatar Generation:   https://agent.runiodev.cloud/webhook/avatar-generation
⚡ Workflow Automation: https://agent.runiodev.cloud/webhook/workflow-automation
```

## 🎨 UI Screenshots

### Homepage Hero Section
- Animated gradient text logo
- Floating particle background
- Professional call-to-action buttons
- Smooth scroll indicators

### Service Cards
- Glassmorphism design effects
- Hover animations and transitions
- Clear service descriptions
- Action buttons linking to forms

### Form Pages
- Professional form design
- Real-time validation
- Loading states and feedback
- Character counters and helpers

## ⚙️ Configuration

### Environment Variables (Optional)
```bash
PORT=3000                           # Server port
NODE_ENV=production                 # Environment
WEBHOOK_BASE_URL=https://agent.runiodev.cloud/webhook
```

### Webhook URLs
Update webhook URLs in each form's JavaScript:

```javascript
// In pages/image-generation.html
const response = await fetch('https://agent.runiodev.cloud/webhook/image-generation', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
});
```

## 🎭 Design System

### Colors
```css
--primary-purple: #8b5cf6
--primary-pink: #ec4899  
--primary-cyan: #06b6d4
--primary-green: #10b981
--dark-bg: #0a0a0a
--dark-surface: #1a1a1a
```

### Typography
- **Primary Font**: Inter (Google Fonts)
- **Hero Text**: 900 weight with gradient
- **Body Text**: 400-500 weight  
- **Buttons**: 600 weight

### Animations
- **Gradient Shift**: 6s ease infinite
- **Float Animation**: 6s ease-in-out infinite
- **Fade In Up**: 1s ease with delays
- **Particle Movement**: Custom orbital animations

## 🔧 Customization

### Adding New Services
1. Create new HTML file in `pages/`
2. Copy form structure from existing pages
3. Update webhook URL for new service
4. Add service card to homepage

### Modifying Design
1. Update CSS variables in `<style>` sections
2. Modify gradient colors and animations
3. Adjust spacing and typography
4. Update particle and orb animations

### Form Fields
1. Add new input fields to forms
2. Update form validation
3. Modify payload structure
4. Test webhook integration

## 📱 Responsive Design

- **Mobile First** approach
- **Breakpoints**: 768px, 1024px, 1200px
- **Grid System**: CSS Grid and Flexbox
- **Touch Friendly** buttons and inputs
- **Optimized Animations** for mobile

## 🛡️ Security Features

- **CORS Protection** with helmet.js
- **Content Security Policy** headers
- **Input Validation** and sanitization
- **Rate Limiting** ready for implementation
- **HTTPS Redirect** in production

## 🚀 Performance

- **Optimized Assets** and minimal dependencies  
- **Efficient Animations** with CSS transforms
- **Lazy Loading** ready for implementation
- **Service Worker** ready for PWA
- **CDN Ready** for static assets

## 📊 Analytics Ready

- **Google Analytics** integration ready
- **Event Tracking** for form submissions
- **Performance Monitoring** with Web Vitals
- **User Journey** tracking capability

## 🔍 SEO Optimized

- **Semantic HTML** structure
- **Meta Tags** and Open Graph
- **JSON-LD Structured** data ready
- **Sitemap** generation ready
- **Mobile Friendly** and fast loading

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)  
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: [/docs](docs/)
- **Issues**: [GitHub Issues](https://github.com/runiodev/studio/issues)
- **Email**: hello@runiodev.cloud

## 🌟 Showcase

Perfect for:
- **Creative Agencies** 
- **AI Startups**
- **Content Creators**
- **Marketing Teams**
- **Design Studios**

## 📈 Roadmap

- [ ] **Dark/Light Mode** toggle
- [ ] **User Authentication** system  
- [ ] **File Upload** functionality
- [ ] **Real-time Preview** features
- [ ] **API Documentation** portal
- [ ] **Analytics Dashboard**

---

**Made with ❤️ by RUNIODEV Team**

*Transform your creative workflow with AI automation*

## ⭐ Star this repository if it helped you!