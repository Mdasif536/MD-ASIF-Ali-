import React, { useEffect, useState, useRef } from 'react';

interface HighlightTextProps {
  children: React.ReactNode;
  color?: 'red' | 'blue';
}

interface ProjectCardProps {
  href: string;
  title: string;
  description: string;
  tools: string;
  color?: 'red' | 'blue';
}

interface ServiceBoxProps {
  title: string;
  description: string;
  color?: 'red' | 'blue';
}

interface PackageCardProps {
  title: string;
  price: string;
  features: string[];
  emoji: string;
  highlight?: boolean;
}

interface CVSectionProps {
  title: string;
  children: React.ReactNode;
}

interface SkillBadgeProps {
  skill: string;
}

export default function Portfolio(): JSX.Element {
  const [currentYear, setCurrentYear] = useState<number>(new Date().getFullYear());
  const [revealedSections, setRevealedSections] = useState<Set<string>>(new Set<string>());
  const sectionRefs = useRef<{ [key: string]: HTMLElement | null }>({});

  useEffect(() => {
    const observer = new IntersectionObserver(
      (entries: IntersectionObserverEntry[]) => {
        entries.forEach((entry: IntersectionObserverEntry) => {
          if (entry.isIntersecting) {
            const id = entry.target.getAttribute('data-section-id');
            if (id) {
              setRevealedSections((prev) => {
                const newSet = new Set(prev);
                newSet.add(id);
                return newSet;
              });
            }
          }
        });
      },
      { threshold: 0.15 }
    );

    const refs: HTMLElement[] = Object.values(sectionRefs.current).filter(
      (ref): ref is HTMLElement => ref !== null
    );
    refs.forEach((ref) => {
      if (ref) observer.observe(ref);
    });

    return () => observer.disconnect();
  }, []);

  const HighlightText: React.FC<HighlightTextProps> = ({ children, color = 'red' }) => {
    const colorClasses = color === 'blue'
      ? 'bg-gradient-to-r from-cyan-400 via-blue-400 to-cyan-600 bg-clip-text text-transparent font-bold inline-block'
      : 'bg-gradient-to-r from-rose-400 via-red-400 to-rose-500 bg-clip-text text-transparent font-bold inline-block';
    
    return <span className={colorClasses}>{children}</span>;
  };

  const ProjectCard: React.FC<ProjectCardProps> = ({ href, title, description, tools, color = 'red' }) => (
    <a
      href={href}
      className="block bg-zinc-900 p-6 rounded-xl transition-all duration-300 hover:-translate-y-2 hover:scale-105 hover:shadow-2xl hover:shadow-black/50 group"
    >
      <h3 className="text-xl mb-2">
        <HighlightText color={color}>{title}</HighlightText>
      </h3>
      <p className="text-gray-400 text-sm">
        {description}<br />
        <span className="text-gray-500 font-semibold">Tools:</span> {tools}
      </p>
    </a>
  );

  const ServiceBox: React.FC<ServiceBoxProps> = ({ title, description, color = 'red' }) => (
    <li className="flex-1 min-w-64 bg-zinc-900 p-6 rounded-xl transition-all duration-300 hover:-translate-y-2 text-center">
      <h4 className="text-lg mb-2">
        <HighlightText color={color}>{title}</HighlightText>
      </h4>
      <p className="text-gray-400">{description}</p>
    </li>
  );

  const PackageCard: React.FC<PackageCardProps> = ({ title, price, features, emoji, highlight = false }) => (
    <div className={`relative bg-zinc-900 p-6 rounded-xl transition-all duration-300 hover:-translate-y-2 hover:shadow-2xl ${
      highlight ? 'border-2 border-red-500' : 'border border-zinc-800'
    }`}>
      {highlight && (
        <span className="absolute -top-3 left-1/2 -translate-x-1/2 bg-red-500 text-white px-3 py-1 rounded-full text-xs font-semibold">
          POPULAR
        </span>
      )}
      <div className="text-3xl mb-3">{emoji}</div>
      <h4 className="text-xl font-bold mb-2">{title}</h4>
      <div className="text-3xl font-bold text-red-500 mb-4">{price}</div>
      <ul className="space-y-2">
        {features.map((feature: string, index: number) => (
          <li key={index} className="text-gray-300 text-sm flex items-start">
            <span className="text-green-500 mr-2">✅</span>
            <span>{feature}</span>
          </li>
        ))}
      </ul>
      <button className="w-full mt-6 px-4 py-2 bg-red-500 hover:bg-red-600 text-white rounded-lg transition-colors font-semibold">
        Choose Plan
      </button>
    </div>
  );

  const CVSection: React.FC<CVSectionProps> = ({ title, children }) => (
    <div className="mb-8">
      <h3 className="text-xl font-bold text-red-500 mb-3">{title}</h3>
      <div className="text-gray-300">{children}</div>
    </div>
  );

  const SkillBadge: React.FC<SkillBadgeProps> = ({ skill }) => (
    <span className="inline-block bg-zinc-800 px-3 py-1 rounded-full text-sm text-gray-300 mr-2 mb-2">
      {skill}
    </span>
  );

  return (
    <div className="min-h-screen bg-zinc-950 text-white overflow-x-hidden relative">
      {/* Background Art */}
      <div className="fixed inset-0 -z-10 overflow-hidden pointer-events-none" aria-hidden="true">
        <div 
          className="absolute -top-32 -left-16 w-96 h-96 rounded-full opacity-30 mix-blend-screen blur-3xl bg-gradient-to-br from-red-600/20 via-pink-500/10 to-transparent animate-pulse"
        />
        <div 
          className="absolute -bottom-32 -right-16 w-96 h-96 rounded-full opacity-30 mix-blend-screen blur-3xl bg-gradient-to-tr from-cyan-500/20 via-blue-500/10 to-transparent animate-bounce"
        />
      </div>

      {/* Skip Link */}
      <a href="#main" className="sr-only focus:not-sr-only focus:fixed focus:left-4 focus:top-4 focus:z-[9999] focus:bg-black focus:px-4 focus:py-2 focus:rounded-lg">
        Skip to content
      </a>

      {/* Header */}
      <header className="min-h-screen flex items-center justify-center flex-col text-center px-6 bg-gradient-to-br from-zinc-950 to-zinc-900">
        <nav aria-label="Primary" className="mb-12">
          <ul className="flex gap-6 list-none p-5 justify-center flex-wrap">
            <li><a href="#about" className="text-gray-300 hover:text-white transition-colors">About</a></li>
            <li><a href="#resume" className="text-gray-300 hover:text-white transition-colors">CV</a></li>
            <li><a href="#projects" className="text-gray-300 hover:text-white transition-colors">Projects</a></li>
            <li><a href="#packages" className="text-gray-300 hover:text-white transition-colors">Packages</a></li>
            <li><a href="#services" className="text-gray-300 hover:text-white transition-colors">Services</a></li>
            <li>
              <a href="#contact" className="inline-block px-6 py-3 bg-red-500 text-white rounded-lg transition-all hover:bg-red-600 hover:-translate-y-0.5 font-semibold">
                Contact
              </a>
            </li>
          </ul>
        </nav>
        <h1 className="text-4xl sm:text-5xl md:text-6xl font-bold mb-4 tracking-wide">MD ASIF Ali</h1>
        <p className="text-lg sm:text-xl text-gray-300">
          <HighlightText>Creative Designer</HighlightText> & <HighlightText color="blue">Motion Graphics Artist</HighlightText>
        </p>
        <p className="text-base text-gray-400 mt-4 italic">
          "Smart design tells stories, animation adds life."
        </p>
      </header>

      {/* Main Content */}
      <main id="main">
        {/* About Section */}
        <section 
          ref={(el) => (sectionRefs.current['about'] = el)}
          data-section-id="about"
          className={`max-w-6xl mx-auto px-6 py-20 transition-all duration-700 ${revealedSections.has('about') ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'}`}
          id="about"
        >
          <h2 className="text-3xl sm:text-4xl font-bold text-center mb-12 relative">
            About Me
            <span className="absolute left-1/2 -translate-x-1/2 -bottom-3 w-20 h-1 bg-red-500 rounded-full"/>
          </h2>
          <p className="leading-relaxed text-lg text-gray-300 max-w-4xl mx-auto text-center" lang="bn">
            আমি একজন <HighlightText>ক্রিয়েটিভ ডিজাইনার</HighlightText> এবং <HighlightText color="blue">মোশন গ্রাফিক্স আর্টিস্ট</HighlightText>।
            <HighlightText>Adobe Photoshop</HighlightText>, <HighlightText>Illustrator</HighlightText> এবং <HighlightText color="blue">After Effects</HighlightText> ব্যবহার করে আমি সোশ্যাল মিডিয়ার জন্য আকর্ষণীয় ভিজ্যুয়াল এবং মোশন কনটেন্ট তৈরি করি।
            আমার কাজের মূল উদ্দেশ্য হলো প্রতিটি ডিজাইনের মাধ্যমে ব্র্যান্ডকে আরও প্রাণবন্ত ও প্রফেশনাল করা।
          </p>
        </section>

        {/* CV/Resume Section */}
        <section 
          ref={(el) => (sectionRefs.current['resume'] = el)}
          data-section-id="resume"
          className={`bg-zinc-900 px-6 py-20 transition-all duration-700 ${revealedSections.has('resume') ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'}`}
          id="resume"
        >
          <div className="max-w-6xl mx-auto">
            <h2 className="text-3xl sm:text-4xl font-bold text-center mb-12 relative">
              Curriculum Vitae
              <span className="absolute left-1/2 -translate-x-1/2 -bottom-3 w-20 h-1 bg-red-500 rounded-full"/>
            </h2>
            
            <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
              {/* Left Column */}
              <div>
                <CVSection title="Career Objective">
                  <p className="leading-relaxed">
                    A passionate and creative Graphic Designer, specializing in premium, minimal, and impactful visual communication. 
                    My design philosophy is smart, elegant, and modern. I usually avoid thumbnail design because it requires flashy visuals, 
                    which conflict with my premium style. However, I can enhance works with motion elements such as animated texts and 
                    simple logo animations using Adobe After Effects.
                  </p>
                </CVSection>

                <CVSection title="Work Experience">
                  <ul className="space-y-2">
                    <li className="flex items-start">
                      <span className="text-red-500 mr-2">•</span>
                      <span>Designed posters and campaign visuals for social media</span>
                    </li>
                    <li className="flex items-start">
                      <span className="text-red-500 mr-2">•</span>
                      <span>Created brand identity assets (logos, colors, typography)</span>
                    </li>
                    <li className="flex items-start">
                      <span className="text-red-500 mr-2">•</span>
                      <span>Designed print and digital layouts</span>
                    </li>
                    <li className="flex items-start">
                      <span className="text-red-500 mr-2">•</span>
                      <span>Added simple text animations and logo motion graphics</span>
                    </li>
                  </ul>
                </CVSection>

                <CVSection title="Core Skills">
                  <div className="mb-3">
                    <p className="font-semibold text-white mb-2">Software:</p>
                    <SkillBadge skill="Adobe Photoshop" />
                    <SkillBadge skill="Adobe Illustrator" />
                  </div>
                  <div className="mb-3">
                    <p className="font-semibold text-white mb-2">Abilities:</p>
                    <SkillBadge skill="Brand Identity & Logo Design" />
                    <SkillBadge skill="Social Media Posters" />
                    <SkillBadge skill="Marketing Creatives" />
                    <SkillBadge skill="Typography" />
                    <SkillBadge skill="Color Theory" />
                  </div>
                  <div>
                    <p className="font-semibold text-white mb-2">Style:</p>
                    <p>Clean, modern, smart visuals</p>
                  </div>
                </CVSection>
              </div>

              {/* Right Column */}
              <div>
                <CVSection title="Motion Graphics">
                  <p className="mb-3">
                    <span className="font-semibold text-white">Adobe After Effects</span> (Basic–Intermediate)
                  </p>
                  <ul className="space-y-2">
                    <li className="flex items-start">
                      <span className="text-cyan-400 mr-2">•</span>
                      <span>Kinetic typography</span>
                    </li>
                    <li className="flex items-start">
                      <span className="text-cyan-400 mr-2">•</span>
                      <span>Simple logo animations</span>
                    </li>
                    <li className="flex items-start">
                      <span className="text-cyan-400 mr-2">•</span>
                      <span>Visual synchronization of design elements</span>
                    </li>
                  </ul>
                </CVSection>

                <CVSection title="Work Philosophy">
                  <p className="italic">
                    Design is not just visuals, it is a language that tells stories. 
                    I use fewer elements while delivering sharp and powerful messages.
                  </p>
                </CVSection>

                <CVSection title="Language Skills">
                  <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div className="bg-zinc-800 p-4 rounded-lg">
                      <p className="font-semibold text-white">Bangla</p>
                      <p className="text-sm">Native</p>
                    </div>
                    <div className="bg-zinc-800 p-4 rounded-lg">
                      <p className="font-semibold text-white">English</p>
                      <p className="text-sm">Functional</p>
                    </div>
                    <div className="bg-zinc-800 p-4 rounded-lg">
                      <p className="font-semibold text-white">Hindi</p>
                      <p className="text-sm">Conversational</p>
                    </div>
                  </div>
                </CVSection>

                <CVSection title="Professional Development">
                  <ul className="space-y-2">
                    <li className="flex items-start">
                      <span className="text-green-500 mr-2">•</span>
                      <span>Self-taught designer with continuous learning habit</span>
                    </li>
                    <li className="flex items-start">
                      <span className="text-green-500 mr-2">•</span>
                      <span>Improving expertise in Adobe Creative Suite</span>
                    </li>
                  </ul>
                </CVSection>

                <div className="bg-zinc-800 p-6 rounded-lg mt-6">
                  <p className="text-white font-semibold mb-2">📁 Portfolio</p>
                  <a 
                    href="https://drive.google.com/drive/folders/18vrOakeugGEyEGsLLK_3fD-qVbCTKp3l"
                    target="_blank"
                    rel="noopener noreferrer"
                    className="inline-flex items-center text-red-500 hover:text-red-400 transition-colors"
                  >
                    <span>View my works on Google Drive</span>
                    <svg className="ml-2 w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                    </svg>
                  </a>
                </div>
              </div>
            </div>

            <div className="text-center mt-8">
              <p className="text-gray-400">
                📍 Andar Killah, Chattogram, Bangladesh | 
                📱 <a href="tel:+8801999534492" className="text-gray-300 hover:text-white"> +88 01999-534492</a> | 
                📧 <a href="mailto:sofimdasifale@gmail.com" className="text-gray-300 hover:text-white"> sofimdasifale@gmail.com</a>
              </p>
            </div>
          </div>
        </section>

        {/* Projects Section */}
        <section 
          ref={(el) => (sectionRefs.current['projects'] = el)}
          data-section-id="projects"
          className={`max-w-6xl mx-auto px-6 py-20 transition-all duration-700 ${revealedSections.has('projects') ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'}`}
          id="projects"
        >
          <h2 className="text-3xl sm:text-4xl font-bold text-center mb-12 relative">
            Selected Projects
            <span className="absolute left-1/2 -translate-x-1/2 -bottom-3 w-20 h-1 bg-red-500 rounded-full"/>
          </h2>
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <ProjectCard
              href="/projects/instagram-campaign"
              title="Instagram Campaign"
              description="বিভিন্ন ব্র্যান্ডের জন্য পোস্টার ও মোশন কনটেন্ট তৈরি।"
              tools="Photoshop, Illustrator, After Effects"
            />
            <ProjectCard
              href="/projects/promo-motion"
              title="Promotional Motion Graphics"
              description="প্রোডাক্ট লঞ্চের জন্য আকর্ষণীয় Promo Motion Graphics Video।"
              tools="After Effects, Photoshop"
              color="blue"
            />
            <ProjectCard
              href="/projects/branding-posters"
              title="Branding Posters"
              description="ব্র্যান্ডিং ও মার্কেটিং ক্যাম্পেইনের জন্য ক্রিয়েটিভ পোস্টার।"
              tools="Illustrator, Photoshop"
            />
          </div>
        </section>

        {/* Packages Section */}
        <section 
          ref={(el) => (sectionRefs.current['packages'] = el)}
          data-section-id="packages"
          className={`bg-zinc-900 px-6 py-20 transition-all duration-700 ${revealedSections.has('packages') ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'}`}
          id="packages"
        >
          <div className="max-w-7xl mx-auto">
            <h2 className="text-3xl sm:text-4xl font-bold text-center mb-12 relative">
              Service Packages
              <span className="absolute left-1/2 -translate-x-1/2 -bottom-3 w-20 h-1 bg-red-500 rounded-full"/>
            </h2>

            {/* Social Media Design Packages */}
            <div className="mb-16">
              <h3 className="text-2xl font-bold mb-3 text-center">🎨 Social Media Design Packages</h3>
              <p className="text-gray-400 text-center mb-8">আকর্ষণীয় এবং প্রফেশনাল সোশ্যাল মিডিয়া পোস্ট ডিজাইন<br/>(Instagram, Facebook, LinkedIn সহ সব প্ল্যাটফর্ম)</p>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                <PackageCard 
                  emoji="📱"
                  title="Basic Package"
                  price="$40"
                  features={[
                    "10টি পোস্ট",
                    "High-quality design",
                    "Optimized size for all platforms",
                    "Delivery in 3 days",
                    "Free: Any one poster animation"
                  ]}
                />
                <PackageCard 
                  emoji="⭐"
                  title="Standard Package"
                  price="$80"
                  features={[
                    "20টি পোস্ট",
                    "Unique & eye-catching designs",
                    "Source files (PSD/AI)",
                    "Delivery in 5 days",
                    "Free: Any two poster animations"
                  ]}
                  highlight={true}
                />
                <PackageCard 
                  emoji="🚀"
                  title="Premium Package"
                  price="$120"
                  features={[
                    "30টি পোস্ট",
                    "Complete monthly content set",
                    "Unlimited revisions",
                    "Priority support",
                    "Delivery in 7 days",
                    "Free: Any three poster animations"
                  ]}
                />
              </div>
            </div>

            {/* Logo Design Packages */}
            <div className="mb-16">
              <h3 className="text-2xl font-bold mb-3 text-center">🔥 Logo Design Packages</h3>
              <p className="text-gray-400 text-center mb-8">ব্র্যান্ডের জন্য ক্রিয়েটিভ ও প্রফেশনাল লোগো ডিজাইন</p>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                <PackageCard 
                  emoji="✏️"
                  title="Simple Logo"
                  price="$50"
                  features={[
                    "1 Initial Concept",
                    "High-resolution PNG",
                    "Delivery in 3 days"
                  ]}
                />
                <PackageCard 
                  emoji="💼"
                  title="Professional Logo"
                  price="$100"
                  features={[
                    "2 Concepts",
                    "Vector files (AI, EPS)",
                    "3 Revisions",
                    "Delivery in 5 days"
                  ]}
                  highlight={true}
                />
                <PackageCard 
                  emoji="👑"
                  title="Brand Identity Logo"
                  price="$200"
                  features={[
                    "3 Unique Concepts",
                    "Full Branding Guide (Fonts, Colors)",
                    "Unlimited revisions",
                    "Source files + Mockups",
                    "Delivery in 7 days"
                  ]}
                />
              </div>
            </div>

            {/* Animation Service Packages */}
            <div>
              <h3 className="text-2xl font-bold mb-3 text-center">🎬 Animation Service Packages</h3>
              <p className="text-gray-400 text-center mb-8">Professional Motion Graphics & Animation Services</p>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                <PackageCard 
                  emoji="🎯"
                  title="Logo Animation"
                  price="$60"
                  features={[
                    "1 Professional Motion Logo",
                    "Full HD (1080p) + Background Music",
                    "Delivery: 3 days"
                  ]}
                />
                <PackageCard 
                  emoji="🎨"
                  title="Poster Animation"
                  price="$80"
                  features={[
                    "1 Eye-Catching Animated Poster",
                    "Smooth Transition + Custom Effects",
                    "Source Files (AE Project File)",
                    "Delivery: 4 days"
                  ]}
                />
                <PackageCard 
                  emoji="🌟"
                  title="Product Mockup Animation"
                  price="$120"
                  features={[
                    "1 Realistic 3D/2D Animated Mockup",
                    "Social Media Optimized (FB, Insta, TikTok)",
                    "Unlimited Revisions",
                    "Delivery: 5 days"
                  ]}
                />
              </div>
            </div>
          </div>
        </section>

        {/* Services Section */}
        <section 
          ref={(el) => (sectionRefs.current['services'] = el)}
          data-section-id="services"
          className={`max-w-6xl mx-auto px-6 py-20 transition-all duration-700 ${revealedSections.has('services') ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'}`}
          id="services"
        >
          <h2 className="text-3xl sm:text-4xl font-bold text-center mb-12 relative">
            My Services
            <span className="absolute left-1/2 -translate-x-1/2 -bottom-3 w-20 h-1 bg-red-500 rounded-full"/>
          </h2>
          <ul className="flex flex-wrap gap-5 justify-center list-none">
            <ServiceBox title="Motion Graphics" description="Dynamic এবং Modern Motion Design" />
            <ServiceBox title="Social Media Content" description="Eye-catching পোস্টার ও ভিজ্যুয়াল" color="blue" />
            <ServiceBox title="Branding Design" description="Professional Brand Posters & Graphics" />
            <ServiceBox title="Promo Videos" description="লঞ্চ/ইভেন্টের জন্য মোশন গ্রাফিক্স ভিডিও" color="blue" />
          </ul>
        </section>

        {/* Contact Section */}
        <section 
          ref={(el) => (sectionRefs.current['contact'] = el)}
          data-section-id="contact"
          className={`bg-zinc-900 border-t border-zinc-800 text-center px-6 py-20 transition-all duration-700 ${revealedSections.has('contact') ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'}`}
          id="contact"
        >
          <div className="max-w-6xl mx-auto">
            <h2 className="text-3xl sm:text-4xl font-bold text-center mb-12 relative">
              <HighlightText>Contact Me</HighlightText>
            </h2>
            <address className="text-gray-300 mb-8 not-italic">
              📧 Email: <a className="text-gray-200 underline decoration-gray-600 hover:text-white" href="mailto:sofimdasifale@gmail.com">sofimdasifale@gmail.com</a><br />
              📱 Phone: <a className="text-gray-200 underline decoration-gray-600 hover:text-white" href="tel:+8801999534492">+880 1999 534 492</a><br />
              📍 Address: Andar Killah, Chattogram, Bangladesh
            </address>
            <a 
              href="mailto:sofimdasifale@gmail.com" 
              className="inline-block mt-5 px-6 py-3 bg-red-500 text-white rounded-lg transition-all hover:bg-red-600 hover:-translate-y-0.5 font-semibold"
              aria-label="Send me an email"
            >
              Get in Touch
            </a>
          </div>
        </section>
      </main>

      {/* Footer */}
      <footer className="px-6 py-6 text-center bg-black text-gray-500 text-sm border-t border-zinc-900">
        <p className="mb-2">
          © {currentYear} MD ASIF Ali • Creative Designer & Motion Graphics Artist
        </p>
        <p className="italic">
          Graphic Designer (Core Focus) | Motion Graphics Enthusiast (Adobe After Effects)
        </p>
      </footer>
    </div>
  );
}
