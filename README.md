<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ankit Kumar | Data Analyst & AI Developer</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height: 1.6; color: #333; background: #f8f9fa; }
        .container { max-width: 1000px; margin: 0 auto; padding: 0 20px; }
        
        /* Header */
        header { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 40px 0; text-align: center; }
        header h1 { font-size: 2.5rem; margin-bottom: 10px; }
        header p { font-size: 1.1rem; opacity: 0.9; }
        .contact-info { margin-top: 15px; font-size: 0.9rem; }
        .contact-info a { color: #fff; text-decoration: none; margin: 0 10px; }
        .contact-info a:hover { text-decoration: underline; }

        /* Navigation */
        nav { background: #fff; box-shadow: 0 2px 5px rgba(0,0,0,0.1); position: sticky; top: 0; z-index: 100; }
        nav ul { list-style: none; display: flex; justify-content: center; flex-wrap: wrap; }
        nav ul li { margin: 0 15px; }
        nav ul li a { text-decoration: none; color: #667eea; font-weight: 600; padding: 15px; display: block; }
        nav ul li a:hover { color: #764ba2; }

        /* Sections */
        section { padding: 60px 0; }
        .section-title { font-size: 1.8rem; margin-bottom: 30px; color: #667eea; text-align: center; border-bottom: 2px solid #667eea; display: inline-block; padding-bottom: 10px; }
        
        /* About */
        .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: center; }
        .about-img { 
            width: 260px; 
            height: 260px; 
            border-radius: 50%; 
            object-fit: cover; 
            border: 6px solid #fff; 
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4); 
            margin: 0 auto; 
            display: block;
        }
        
        /* Skills */
        .skills-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; }
        .skill-card { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); text-align: center; }
        .skill-card h3 { color: #667eea; margin-bottom: 10px; }
        .skill-card ul { list-style: none; text-align: left; }
        .skill-card li { margin: 8px 0; font-size: 0.9rem; }

        /* Projects */
        .projects-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
        .project-card { background: white; border-radius: 10px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.1); transition: transform 0.3s; }
        .project-card:hover { transform: translateY(-5px); }
        .project-img { height: 180px; background: #e9ecef; display: flex; align-items: center; justify-content: center; color: #666; font-size: 0.9rem; }
        .project-content { padding: 20px; }
        .project-content h3 { color: #667eea; margin-bottom: 10px; font-size: 1.2rem; }
        .project-content p { font-size: 0.9rem; color: #666; margin-bottom: 15px; }
        .project-tech { font-size: 0.8rem; color: #764ba2; margin-bottom: 15px; font-weight: 600; }
        .project-links { display: flex; gap: 10px; }
        .btn { padding: 10px 20px; border-radius: 5px; text-decoration: none; font-weight: 600; font-size: 0.9rem; display: inline-block; }
        .btn-primary { background: #667eea; color: white; }
        .btn-primary:hover { background: #764ba2; }
        .btn-outline { border: 2px solid #667eea; color: #667eea; }
        .btn-outline:hover { background: #667eea; color: white; }

        /* Education & Certs */
        .edu-grid { display: grid; gap: 20px; }
        .edu-card { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-left: 4px solid #667eea; }
        .edu-card h3 { color: #667eea; margin-bottom: 5px; }
        .edu-card p { margin: 5px 0; font-size: 0.9rem; color: #666; }

        /* Contact */
        .contact-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; }
        .contact-card { background: white; padding: 30px; border-radius: 10px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .contact-card h3 { color: #667eea; margin-bottom: 15px; }
        .contact-card p { margin: 10px 0; font-size: 0.95rem; }
        .contact-card a { color: #667eea; text-decoration: none; font-weight: 600; }
        .contact-card a:hover { text-decoration: underline; }

        /* Footer */
        footer { background: #333; color: white; text-align: center; padding: 30px 0; font-size: 0.9rem; }
        footer a { color: #764ba2; text-decoration: none; }
        footer a:hover { text-decoration: underline; }

        /* Responsive */
        @media (max-width: 768px) {
            .about-grid { grid-template-columns: 1fr; }
            .about-img { width: 200px; height: 200px; }
            header h1 { font-size: 2rem; }
        }
    </style>
</head>
<body>

<header>
    <div class="container">
        <h1>Ankit Kumar</h1>
        <p>B.Tech in Artificial Intelligence & Data Science | LNCT, Bhopal</p>
        <div class="contact-info">
            📍 Bhopal, Madhya Pradesh &nbsp;|&nbsp; 📞 +91-8826443906 &nbsp;|&nbsp; ✉️ ak9350208455@gmail.com
        </div>
        <div style="margin-top: 15px;">
            <a href="https://www.linkedin.com/in/ankit-kumar-73226a31a" target="_blank">LinkedIn</a> |
            <a href="https://github.com/ak9350208455-collab" target="_blank">GitHub</a> |
            <a href="https://www.geeksforgeeks.org/profile/ak935020szg" target="_blank">GeeksforGeeks</a>
        </div>
    </div>
</header>

<nav>
    <div class="container">
        <ul>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#education">Education</a></li>
            <li><a href="#certifications">Certifications</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </div>
</nav>

<section id="about">
    <div class="container">
        <h2 class="section-title">About Me</h2>
        <div class="about-grid">
            <img src="profile.jpg" alt="Ankit Kumar" class="about-img">
            <div>
                <p>Motivated B.Tech graduate in Artificial Intelligence and Data Science from LNCT, Bhopal, with skills in Power BI, Excel, Python, and Data Visualization.</p>
                <p>Experienced in developing interactive dashboards and AI-based applications. Strong understanding of data analysis, data cleaning, KPI development, and reporting.</p>
                <p>Seeking an entry-level <strong>Data Analyst</strong> or <strong>Business Intelligence Analyst</strong> role.</p>
                <br>
                <a href="#" class="btn btn-primary">Download Resume</a>
            </div>
        </div>
    </div>
</section>

<section id="skills">
    <div class="container">
        <h2 class="section-title">Technical Skills</h2>
        <div class="skills-grid">
            <div class="skill-card">
                <h3>Languages</h3>
                <ul>
                    <li>Python</li>
                    <li>SQL</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3>Libraries</h3>
                <ul>
                    <li>Pandas</li>
                    <li>NumPy</li>
                    <li>Matplotlib</li>
                    <li>Seaborn</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3>BI & Visualization</h3>
                <ul>
                    <li>Power BI</li>
                    <li>Power Query</li>
                    <li>DAX</li>
                    <li>Excel</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3>Tools</h3>
                <ul>
                    <li>Jupyter Notebook</li>
                    <li>Google Colab</li>
                    <li>VS Code</li>
                    <li>Git & GitHub</li>
                    <li>MySQL</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3>Cloud (Azure)</h3>
                <ul>
                    <li>Azure ML</li>
                    <li>Azure Storage</li>
                    <li>Azure Data Factory</li>
                    <li>IaaS / PaaS / SaaS</li>
                </ul>
            </div>
            <div class="skill-card">
                <h3>Frameworks</h3>
                <ul>
                    <li>FastAPI</li>
                    <li>React.js</li>
                    <li>TypeScript</li>
                    <li>Electron</li>
                </ul>
            </div>
        </div>
    </div>
</section>

<section id="projects">
    <div class="container">
        <h2 class="section-title">Featured Projects</h2>
        <div class="projects-grid">
            
            <!-- Project 1 -->
            <div class="project-card">
                <div class="project-img">📊 Blinkit Dashboard</div>
                <div class="project-content">
                    <h3>Blinkit Sales Analysis Dashboard</h3>
                    <p>Interactive Power BI dashboard analyzing sales performance, product categories, customer ratings, and outlet-wise business trends with KPI cards and visualizations.</p>
                    <div class="project-tech">Power BI · Power Query · DAX · Excel</div>
                    <div class="project-links">
                        <a href="https://github.com/ak9350208455-collab/blinkit-sales-dashboard" class="btn btn-primary">View Repo</a>
                    </div>
                </div>
            </div>

            <!-- Project 2 -->
            <div class="project-card">
                <div class="project-img">🍎 Stock Dashboard</div>
                <div class="project-content">
                    <h3>Apple Inc. Stock Market Analysis</h3>
                    <p>Analyzed Apple's historical stock performance, price fluctuations, and trading volume over 100 days using Alpha Vantage API data and Power BI.</p>
                    <div class="project-tech">Power BI · Alpha Vantage API · Data Visualization</div>
                    <div class="project-links">
                        <a href="https://github.com/ak9350208455-collab/apple-stock-dashboard" class="btn btn-primary">View Repo</a>
                    </div>
                </div>
            </div>

            <!-- Project 3 -->
            <div class="project-card">
                <div class="project-img">🤖 U.G.A.N.A.</div>
                <div class="project-content">
                    <h3>U.G.A.N.A. — AI Desktop Assistant</h3>
                    <p>AI-powered desktop assistant with conversational AI, voice synthesis, Windows automation, and real-time system monitoring using FastAPI, React, and Electron.</p>
                    <div class="project-tech">Python · FastAPI · React · TypeScript · Electron · Gemini API</div>
                    <div class="project-links">
                        <a href="https://github.com/ak9350208455-collab/ugana-ai-assistant" class="btn btn-primary">View Repo</a>
                    </div>
                </div>
            </div>

        </div>
    </div>
</section>

<section id="education">
    <div class="container">
        <h2 class="section-title">Education</h2>
        <div class="edu-grid">
            <div class="edu-card">
                <h3>B.Tech — Artificial Intelligence & Data Science</h3>
                <p><strong>Lakshmi Narain College of Technology, Bhopal</strong></p>
                <p>CGPA: 7.09/10 &nbsp;|&nbsp; Completion Year: 2027</p>
            </div>
            <div class="edu-card">
                <h3>Diploma — Civil</h3>
                <p><strong>Netaji Subhas Institute of Technology, Bihta, Bihar</strong></p>
                <p>CGPA: 8.18/10</p>
            </div>
        </div>
    </div>
</section>

<section id="certifications">
    <div class="container">
        <h2 class="section-title">Certifications</h2>
        <div class="edu-grid">
            <div class="edu-card">
                <h3>Python Programming for Data Science</h3>
                <p>National Institute of Electronics and Information Technology (NIELIT), Patna, Bihar</p>
            </div>
            <div class="edu-card">
                <h3>Certificate Course in Python Programming</h3>
                <p>NIELIT</p>
            </div>
            <div class="edu-card">
                <h3>Industry Training & Internship in AutoCAD Civil</h3>
                <p>NIELIT</p>
            </div>
            <div class="edu-card">
                <h3>Python for Data Science</h3>
                <p>NPTEL</p>
            </div>
        </div>
    </div>
</section>

<section id="contact" style="background: #fff;">
    <div class="container">
        <h2 class="section-title">Contact Me</h2>
        <div class="contact-grid">
            <div class="contact-card">
                <h3>📞 Phone</h3>
                <p>+91-8826443906</p>
            </div>
            <div class="contact-card">
                <h3>✉️ Email</h3>
                <p><a href="mailto:ak9350208455@gmail.com">ak9350208455@gmail.com</a></p>
            </div>
            <div class="contact-card">
                <h3>🔗 LinkedIn</h3>
                <p><a href="https://www.linkedin.com/in/ankit-kumar-73226a31a" target="_blank">linkedin.com/in/ankit-kumar-73226a31a</a></p>
            </div>
            <div class="contact-card">
                <h3>🐙 GitHub</h3>
                <p><a href="https://github.com/ak9350208455-collab" target="_blank">github.com/ak9350208455-collab</a></p>
            </div>
        </div>
    </div>
</section>

<footer>
    <div class="container">
        <p>&copy; 2026 Ankit Kumar. Built with ❤️ for Data Analytics & AI.</p>
    </div>
</footer>

</body>
</html><img width="970" height="1280" alt="WhatsApp Image 2026-12-09 at 03 32 34" src="https://github.com/user-attachments/assets/bd00df34-2a25-46f4-b7a5-33a442fdb9ec" />

