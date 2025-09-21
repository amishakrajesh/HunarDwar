import React, { useState, useEffect } from 'react';
import { HeroSection } from './components/HeroSection';
import { BrandShowcase } from './components/BrandShowcase';
import { GoogleAISection } from './components/GoogleAISection';
import { SolutionHighlights } from './components/SolutionHighlights';
import { DigitalIndiaSection } from './components/DigitalIndiaSection';
import { CraftCategories } from './components/CraftCategories';
import { FeaturesSection } from './components/FeaturesSection';
import { ArtisanDashboard } from './components/ArtisanDashboard';


export default function App() {
  const [language, setLanguage] = useState('en');

  const toggleLanguage = () => {
    setLanguage(prev => prev === 'en' ? 'hi' : 'en');
  };

  // Add custom animations and styles to the document
  useEffect(() => {
    const style = document.createElement('style');
    style.textContent = `
      @keyframes fade-in-up {
        from {
          opacity: 0;
          transform: translateY(30px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }
      
      @keyframes float {
        0%, 100% { transform: translateY(0px); }
        50% { transform: translateY(-20px); }
      }
      
      @keyframes shine {
        0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); opacity: 0; }
        50% { opacity: 1; }
        100% { transform: translateX(100%) translateY(100%) rotate(45deg); opacity: 0; }
      }
      
      .animate-fade-in-up {
        animation: fade-in-up 1s ease-out;
      }
      
      .animate-fade-in-up.delay-100 {
        animation: fade-in-up 1s ease-out 0.1s both;
      }
      
      .animate-fade-in-up.delay-200 {
        animation: fade-in-up 1s ease-out 0.2s both;
      }
      
      .animate-fade-in-up.delay-300 {
        animation: fade-in-up 1s ease-out 0.3s both;
      }
      
      .animate-fade-in-up.delay-500 {
        animation: fade-in-up 1s ease-out 0.5s both;
      }
      
      .animate-fade-in-up.delay-600 {
        animation: fade-in-up 1s ease-out 0.6s both;
      }
      
      .animate-float {
        animation: float 3s ease-in-out infinite;
      }
      
      .floating:nth-child(2) {
        animation-delay: 0.5s;
      }
      
      .floating:nth-child(3) {
        animation-delay: 1s;
      }
      
      .floating:nth-child(4) {
        animation-delay: 1.5s;
      }
      
      .floating:nth-child(5) {
        animation-delay: 2s;
      }
      
      .floating:nth-child(6) {
        animation-delay: 2.5s;
      }
      
      body {
        background: linear-gradient(135deg, #ff9933 0%, #ffffff 50%, #138808 100%);
        min-height: 100vh;
        overflow-x: hidden;
      }
      
      .gradient-orange-green {
        background: linear-gradient(45deg, #ff9933, #138808);
      }
      
      .gradient-blue-green {
        background: linear-gradient(45deg, #4285F4, #34A853);
      }
      
      .border-3 {
        border-width: 3px;
      }
      
      /* Ensure proper text rendering */
      .gradient-text {
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
      }
      
      /* Fix gradient text rendering issues */
      h1 {
        font-feature-settings: 'kern' 1;
        text-rendering: optimizeLegibility;
      }
    `;
    document.head.appendChild(style);
    
    return () => {
      document.head.removeChild(style);
    };
  }, []);

  return (
    <div className="min-h-screen">
      {/* Google Cloud Badge */}
      <div className="fixed top-5 left-5 z-50 bg-white px-4 py-2 rounded-full border-2 border-blue-500 text-blue-500 text-sm shadow-lg">
        🚀 Powered by Google Cloud AI
      </div>

      {/* Language Selector */}
      <div 
        className="fixed top-5 right-5 z-50 bg-white/95 backdrop-blur-sm px-6 py-3 rounded-full border-2 border-orange-400 cursor-pointer transition-all duration-300 hover:bg-orange-400 hover:text-white hover:scale-105 shadow-lg"
        onClick={toggleLanguage}
      >
        <span className="font-semibold">
          {language === 'en' ? 'हिंदी' : 'English'}
        </span>
      </div>

      {/* Hero Section */}
      <HeroSection language={language} />

      {/* Main Content */}
      <div className="bg-white relative z-10 rounded-t-[50px] -mt-12 overflow-hidden">
        <div className="pt-16">
          {/* Brand Showcase Section */}
          <BrandShowcase language={language} />

          {/* Google AI Capabilities Section */}
          <GoogleAISection language={language} />

          {/* Solution Highlights */}
          <SolutionHighlights language={language} />

          {/* Digital India Initiative */}
          <DigitalIndiaSection language={language} />

          {/* Indian Craft Categories */}
          <CraftCategories language={language} />

          {/* Features Section */}
          <FeaturesSection language={language} />

          {/* Artisan Dashboard */}
          <ArtisanDashboard language={language} />

          {/* Footer */}
          <footer className="bg-gray-900 text-white py-12 px-6">
            <div className="max-w-7xl mx-auto text-center">
              <p 
                className="text-gray-300 mb-6 text-lg"
                style={{
                  fontFamily: language === 'hi' ? '"Noto Sans Devanagari", "Mangal", "Shree Devanagari 714", system-ui, -apple-system, sans-serif' : 'system-ui, -apple-system, sans-serif',
                  lineHeight: language === 'hi' ? '1.6' : '1.5'
                }}
              >
                {language === 'en' 
                  ? 'Empowering Indian Artisans with Google Cloud AI Technology'
                  : 'Google Cloud AI तकनीक के साथ भारतीय कारीगरों को सशक्त बनाना'
                }
              </p>
              <div 
                className="flex flex-wrap justify-center items-center gap-4 text-sm text-gray-400"
                style={{
                  fontFamily: language === 'hi' ? '"Noto Sans Devanagari", "Mangal", "Shree Devanagari 714", system-ui, -apple-system, sans-serif' : 'system-ui, -apple-system, sans-serif'
                }}
              >
                <span>© 2024 {language === 'en' ? 'HunarDwar' : 'हुनरद्वार'} Platform</span>
                <span className="hidden sm:inline">•</span>
                <span>{language === 'en' ? 'Powered by Google Cloud' : 'Google Cloud द्वारा संचालित'}</span>
                <span className="hidden sm:inline">•</span>
                <span>{language === 'en' ? 'Made for Digital India' : 'डिजिटल इंडिया के लिए निर्मित'}</span>
              </div>
            </div>
          </footer>
        </div>
      </div>
    </div>
  );
}
