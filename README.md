import React, { useState, useEffect, useRef } from 'react';
import { Code2, Terminal, Wrench, Brain, Sparkles, Zap, Search, Target, Server, Layout, Database, Github, ChevronDown, Quote } from 'lucide-react';

// --- Custom Hooks ---

// 1. Scroll Animation Hook
const useScrollAnimation = () => {
  const [isVisible, setIsVisible] = useState(false);
  const domRef = useRef();

  useEffect(() => {
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          setIsVisible(true);
        }
      });
    }, { threshold: 0.1 });

    const currentRef = domRef.current;
    if (currentRef) observer.observe(currentRef);
    return () => {
      if (currentRef) observer.unobserve(currentRef);
    };
  }, []);

  return [domRef, isVisible];
};

// 2. Typewriter Effect Component
const Typewriter = ({ words }) => {
  const [text, setText] = useState('');
  const [wordIndex, setWordIndex] = useState(0);
  const [isDeleting, setIsDeleting] = useState(false);

  useEffect(() => {
    const currentWord = words[wordIndex];
    const typeSpeed = isDeleting ? 50 : 100;
    
    const timeout = setTimeout(() => {
      if (!isDeleting && text === currentWord) {
        setTimeout(() => setIsDeleting(true), 1500);
      } else if (isDeleting && text === '') {
        setIsDeleting(false);
        setWordIndex((prev) => (prev + 1) % words.length);
      } else {
        setText(currentWord.substring(0, text.length + (isDeleting ? -1 : 1)));
      }
    }, text === currentWord && !isDeleting ? 1500 : typeSpeed);

    return () => clearTimeout(timeout);
  }, [text, isDeleting, wordIndex, words]);

  return (
    <span className="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500 border-r-2 border-cyan-400 pr-1 animate-pulse">
      {text}
    </span>
  );
};

// --- Main App Component ---
export default function App() {
  const [stylesLoaded, setStylesLoaded] = useState(false);

  // Inject Custom CSS for Animations
  useEffect(() => {
    const style = document.createElement('style');
    style.innerHTML = `
      @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Fira+Code:wght@400;600&display=swap');
      
      :root {
        --bg-color: #0f172a;
      }
      
      body {
        background-color: var(--bg-color);
        color: #f8fafc;
        font-family: 'Cairo', sans-serif;
        overflow-x: hidden;
      }

      .font-mono {
        font-family: 'Fira Code', monospace;
      }

      /* Custom Animations */
      @keyframes float {
        0% { transform: translateY(0px); }
        50% { transform: translateY(-15px); }
        100% { transform: translateY(0px); }
      }
      .animate-float {
        animation: float 4s ease-in-out infinite;
      }
      .animate-float-delayed {
        animation: float 4s ease-in-out 2s infinite;
      }

      @keyframes glow {
        0%, 100% { box-shadow: 0 0 15px rgba(34, 211, 238, 0.2); }
        50% { box-shadow: 0 0 30px rgba(34, 211, 238, 0.6); }
      }
      .glow-effect:hover {
        animation: glow 1.5s infinite;
      }

      .fade-up {
        opacity: 0;
        transform: translateY(30px);
        transition: opacity 0.8s ease-out, transform 0.8s ease-out;
      }
      .fade-up.visible {
        opacity: 1;
        transform: translateY(0);
      }

      .glass-card {
        background: rgba(30, 41, 59, 0.6);
        backdrop-filter: blur(12px);
        -webkit-backdrop-filter: blur(12px);
        border: 1px solid rgba(255, 255, 255, 0.1);
      }
      
      /* Background gradient mesh */
      .bg-mesh {
        background-image: 
          radial-gradient(at 40% 20%, rgba(14, 165, 233, 0.15) 0px, transparent 50%),
          radial-gradient(at 80% 0%, rgba(99, 102, 241, 0.15) 0px, transparent 50%),
          radial-gradient(at 0% 50%, rgba(168, 85, 247, 0.15) 0px, transparent 50%);
        background-color: #0f172a;
      }
    `;
    document.head.appendChild(style);
    setStylesLoaded(true);
    return () => document.head.removeChild(style);
  }, []);

  if (!stylesLoaded) return null;

  return (
    <div className="min-h-screen bg-mesh text-slate-200 selection:bg-cyan-500 selection:text-white">
      {/* Hero Section */}
      <section className="relative min-h-screen flex flex-col items-center justify-center text-center px-4">
        {/* Floating background elements */}
        <div className="absolute top-1/4 left-1/4 w-32 h-32 bg-blue-500 rounded-full mix-blend-multiply filter blur-3xl opacity-20 animate-float"></div>
        <div className="absolute top-1/3 right-1/4 w-32 h-32 bg-purple-500 rounded-full mix-blend-multiply filter blur-3xl opacity-20 animate-float-delayed"></div>

        <div className="z-10 fade-up visible space-y-6">
          <div className="inline-block p-3 rounded-2xl glass-card mb-4 animate-float">
            <span className="text-4xl">👋</span>
          </div>
          <h1 className="text-5xl md:text-7xl font-bold tracking-tight">
            Hi, I'm <span className="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">Omar</span>
          </h1>
          <div className="text-2xl md:text-3xl font-mono h-12 mt-4 font-semibold">
            &gt; <Typewriter words={['Software Developer', 'Clean Code Advocate', 'Problem Solver', 'Continuous Learner']} />
          </div>
          
          <div className="pt-12 animate-bounce">
            <ChevronDown className="w-8 h-8 mx-auto text-slate-400" />
          </div>
        </div>
      </section>

      {/* About Section */}
      <FadeInSection>
        <div className="max-w-4xl mx-auto px-4 py-20" dir="rtl">
          <div className="glass-card p-8 md:p-12 rounded-3xl relative overflow-hidden group">
            <div className="absolute top-0 right-0 w-32 h-32 bg-cyan-500/10 rounded-full blur-3xl group-hover:bg-cyan-500/20 transition-all duration-500"></div>
            <div className="flex items-center gap-4 mb-6 text-cyan-400">
              <Brain className="w-8 h-8" />
              <h2 className="text-3xl font-bold">عن المطور</h2>
            </div>
            <p className="text-xl leading-relaxed text-slate-300">
              أنا مطور أركز على بناء حلول حقيقية وليس مجرد كتابة كود. 
              أهتم بتطوير نفسي بشكل مستمر وأعمل على فهم عميق للتقنيات التي أستخدمها، 
              مع التركيز على الأداء، القابلية للتوسع، وجودة الكود.
            </p>
          </div>
        </div>
      </FadeInSection>

      {/* Skills Section */}
      <FadeInSection>
        <div className="max-w-6xl mx-auto px-4 py-20">
          <h2 className="text-3xl font-bold text-center mb-12">⚙️ Technical Skills</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            
            <SkillCard 
              icon={<Code2 className="w-6 h-6" />}
              title="Languages"
              skills={['JavaScript', 'Python', 'C++']}
              color="from-yellow-400 to-orange-500"
            />
            <SkillCard 
              icon={<Layout className="w-6 h-6" />}
              title="Web"
              skills={['HTML', 'CSS', 'React', 'Node.js']}
              color="from-cyan-400 to-blue-500"
            />
            <SkillCard 
              icon={<Wrench className="w-6 h-6" />}
              title="Tools"
              skills={['Git', 'GitHub', 'REST APIs', 'Databases']}
              color="from-purple-400 to-pink-500"
            />
          </div>
        </div>
      </FadeInSection>

      {/* Approach & Philosophy Grid */}
      <FadeInSection>
        <div className="max-w-6xl mx-auto px-4 py-20" dir="rtl">
          <h2 className="text-3xl font-bold text-center mb-12 text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-400">🧩 منهجية العمل</h2>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <ApproachCard icon={<Search />} title="الفهم قبل البرمجة" desc="أركز على فهم المشكلة قبل كتابة الحل." />
            <ApproachCard icon={<Sparkles />} title="كود نظيف" desc="أكتب كود نظيف (Clean Code) وسهل الصيانة." />
            <ApproachCard icon={<Zap />} title="الأداء العالي" desc="أهتم بالأداء وتحسين تجربة المستخدم." />
            <ApproachCard icon={<Server />} title="تحليل الأنظمة" desc="أحب تحليل الأنظمة وفهم كيف تعمل داخليًا." />
          </div>

          <div className="mt-12 glass-card p-8 rounded-3xl border-l-4 border-r-0 border-cyan-500">
            <h3 className="text-2xl font-bold mb-4 flex items-center gap-3"><Target className="text-cyan-400" /> فلسفة المشاريع</h3>
            <p className="text-lg text-slate-300">
              مشاريعي ليست فقط للتجربة، بل لبناء شيء مفيد أو لتعلم عميق لتقنية معينة.
              كل مشروع يمثل خطوة حقيقية في تطوير مستواي.
            </p>
          </div>
        </div>
      </FadeInSection>

      {/* Current Focus */}
      <FadeInSection>
        <div className="max-w-4xl mx-auto px-4 py-20" dir="rtl">
          <div className="glass-card p-10 rounded-3xl relative overflow-hidden">
             <div className="absolute -left-10 -top-10 w-40 h-40 bg-purple-500/10 rounded-full blur-3xl"></div>
             <h2 className="text-3xl font-bold mb-8 flex items-center gap-3">🚀 التركيز الحالي</h2>
             <ul className="space-y-4">
                <FocusItem text="تطوير مهاراتي في Full Stack Development" />
                <FocusItem text="بناء مشاريع واقعية وقابلة للاستخدام" />
                <FocusItem text="تعلم مفاهيم متقدمة في البرمجة وهندسة البرمجيات" />
             </ul>
          </div>
        </div>
      </FadeInSection>

      {/* GitHub Activity */}
      <FadeInSection>
        <div className="max-w-6xl mx-auto px-4 py-20 text-center">
          <h2 className="text-3xl font-bold mb-12 flex items-center justify-center gap-3">
            <Github className="w-8 h-8" /> GitHub Activity
          </h2>
          <div className="flex flex-col lg:flex-row items-center justify-center gap-6">
            {/* Using transparent radical theme for better integration */}
            <img 
              src="https://github-readme-stats.vercel.app/api?username=OMARMUTHANADEV1&show_icons=true&theme=radical&hide_border=true&bg_color=1e293b" 
              alt="Omar's GitHub Stats" 
              className="rounded-2xl shadow-2xl hover:scale-105 transition-transform duration-300 w-full max-w-md"
            />
            <img 
              src="https://github-readme-stats.vercel.app/api/top-langs/?username=OMARMUTHANADEV1&layout=compact&theme=radical&hide_border=true&bg_color=1e293b" 
              alt="Omar's Top Languages" 
              className="rounded-2xl shadow-2xl hover:scale-105 transition-transform duration-300 w-full max-w-md"
            />
          </div>
        </div>
      </FadeInSection>

      {/* Quote Footer */}
      <FadeInSection>
        <footer className="max-w-4xl mx-auto px-4 py-24 text-center">
          <Quote className="w-12 h-12 mx-auto text-cyan-500/50 mb-6" />
          <p className="text-2xl md:text-4xl font-bold font-mono text-transparent bg-clip-text bg-gradient-to-r from-slate-200 to-slate-400 italic mb-8">
            "Great developers don't just write code, <br className="hidden md:block"/> they understand systems."
          </p>
          <div className="w-24 h-1 bg-gradient-to-r from-cyan-500 to-blue-500 mx-auto rounded-full"></div>
          <p className="mt-12 text-slate-500 font-mono text-sm">
             © 2026 Omar Muthana Dev. Architecting Solutions.
          </p>
        </footer>
      </FadeInSection>
    </div>
  );
}

// --- Sub Components ---

const FadeInSection = ({ children }) => {
  const [ref, isVisible] = useScrollAnimation();
  return (
    <div ref={ref} className={`fade-up ${isVisible ? 'visible' : ''}`}>
      {children}
    </div>
  );
};

const SkillCard = ({ icon, title, skills, color }) => (
  <div className="glass-card p-6 rounded-2xl hover:-translate-y-2 transition-transform duration-300 glow-effect">
    <div className={`w-12 h-12 rounded-xl bg-gradient-to-br ${color} p-3 flex items-center justify-center text-white mb-6 shadow-lg`}>
      {icon}
    </div>
    <h3 className="text-xl font-bold mb-4">{title}</h3>
    <div className="flex flex-wrap gap-2">
      {skills.map(skill => (
        <span key={skill} className="px-3 py-1 text-sm bg-slate-800/80 border border-slate-700 rounded-full font-mono text-slate-300 hover:text-white hover:border-cyan-500 transition-colors">
          {skill}
        </span>
      ))}
    </div>
  </div>
);

const ApproachCard = ({ icon, title, desc }) => (
  <div className="glass-card p-6 rounded-2xl flex gap-4 hover:bg-slate-800/40 transition-colors group">
    <div className="mt-1 p-3 rounded-lg bg-cyan-500/10 text-cyan-400 group-hover:bg-cyan-500 group-hover:text-white transition-colors h-fit">
      {icon}
    </div>
    <div>
      <h3 className="text-xl font-bold mb-2">{title}</h3>
      <p className="text-slate-400">{desc}</p>
    </div>
  </div>
);

const FocusItem = ({ text }) => (
  <li className="flex items-center gap-4 text-lg">
    <div className="w-2 h-2 rounded-full bg-cyan-400 shadow-[0_0_10px_rgba(34,211,238,0.8)]"></div>
    <span className="text-slate-300">{text}</span>
  </li>
);
