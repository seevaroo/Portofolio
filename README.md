<div align="center">

# Developer Portfolio Website

🌐 **Language:** [Bahasa Indonesia](README.id.md)

**Modern, Interactive & Responsive Web Portfolio — Engineered with Futuristic Dark-Mode Architecture and 3D Simulation.**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)

[Live Demo](#live-demo) • [Key Features](#key-features) • [Tech Stack](#tech-stack) • [Running Locally](#running-locally) • [Application Flow](#application-flow-flowchart) • [Contact](#developer-contact)

</div>

---

## About the Project

**Developer Portfolio Website** is the personal portfolio site of **Alvaro Raka Pratama** (Software Engineering), built to professionally showcase projects, technical competencies, certifications, and achievements. This website emphasizes a dark-mode design set against a dynamic starfield background along with WebGL-based visual interactions.

---

## Key Features

1. **Modern Dark-Mode & Interactive 3D Hero**
   - An interactive 3D lanyard-style ID card powered by Three.js that responds to tugs and cursor movements with realistic physics.
   - Typing effect animation, quick-access buttons to projects, CV link, and a dynamic starfield background.
2. **Interactive Project Showcase**
   - Interactive project cards with spotlight effects and visual previews.
   - Detailed project modal complete with summaries, lists of technologies used, and direct links to **Preview / Live Demo** (Figma) and **Source Code** (GitHub).
   - Dedicated tabs for **Certificates**, **Achievements**, and **Tech Stack**.
3. **Developer Profile & Skills / Tech Stack Section**
   - Developer profile overview, software engineering philosophy, achievement statistics, and educational background.
   - Structured tech stack showcase covering web development, mobile development, and database management.
4. **Contact Form & Responsive Navigation**
   - Responsive floating capsule navbar adaptive to desktop, tablet, and mobile viewports.
   - Direct messaging form (**Contact Me**) integrated with email delivery and a cloud-based public comment feed.

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework & Library** | Next.js 16 (App Router), React 19 |
| **Programming Languages** | TypeScript 5, JavaScript (ES6+), HTML5, CSS3 |
| **Styling & UI** | Tailwind CSS v4, Lucide React Icons |
| **3D Graphics & Animation** | Three.js (WebGL), GSAP |
| **Database & API** | Supabase (PostgreSQL REST API), Web3Forms API |

---

## Application Flow (Flowchart)

```mermaid
flowchart TD
    Start(["Visitor Opens Website"]) --> LoadApp["Initialize Next.js App & Starfield Background"]
    LoadApp --> Navbar["Display Floating Responsive Navbar (Desktop & Mobile)"]

    Navbar --> SecHome["Hero Section (#home)"]
    Navbar --> SecAbout["About Section (#about)"]
    Navbar --> SecPort["Portfolio Section (#portfolio)"]
    Navbar --> SecContact["Contact Section (#contact)"]

    subgraph SG_Hero["1. Hero & 3D Interaction"]
        SecHome --> Lanyard["Render 3D Lanyard ID Card (Three.js)"]
        SecHome --> HeroInfo["Intro Text & Typing Animation (Alvaro Raka Pratama)"]
        HeroInfo --> CTAViewProj["View Project Button"]
        HeroInfo --> CTAViewCV["View CV Button (Open Google Drive PDF)"]
        HeroInfo --> CTAContact["Contact Me Button"]
    end

    CTAViewProj --> SecPort
    CTAContact --> SecContact

    subgraph SG_About["2. Developer Profile & Education"]
        SecAbout --> Bio["Profile & Engineering Philosophy"]
        SecAbout --> Edu["Education History & Achievement Stats"]
    end

    subgraph SG_Portfolio["3. Portfolio Showcase & Tech Stack"]
        SecPort --> Tabs{"Select Portfolio Tab"}
        Tabs -->|Projects| TabProj["Interactive Project Cards List"]
        Tabs -->|Certificates| TabCert["Certificates Gallery"]
        Tabs -->|Achievements| TabAch["Achievements Gallery"]
        Tabs -->|Tech Stack| TabTech["Skills & Technologies Grid"]

        TabProj --> KlikProj["Click Card / Details Button"]
        KlikProj --> ModalProj["Project Details & Tech Stack Modal"]
        ModalProj --> LinkAksi{"Project Link Type"}
        LinkAksi -->|Figma| OpenFigma["Open Figma Design Preview"]
        LinkAksi -->|GitHub| OpenRepo["Open Source Code Repository"]

        TabCert --> ModalCert["Certificate Preview Modal"]
        TabAch --> ModalAch["Achievement Preview Modal"]
    end

    subgraph SG_Contact["4. Contact & Realtime Comments"]
        SecContact --> FormChoice{"Choose Visitor Action"}
        FormChoice -->|Send Email Message| FormEmail["Enter Name, Email & Message"]
        FormEmail --> Web3Forms["Send via Web3Forms API"]
        Web3Forms --> EmailValid{"Sent Successfully?"}
        EmailValid -->|Yes| MsgSuccess["Show Success Notification & Deliver to Gmail"]
        EmailValid -->|No| MsgErr["Show Error Message"]

        FormChoice -->|Post Public Comment| FormComment["Enter Name, Message & Optional Photo"]
        FormComment --> SupabasePost["POST to Supabase PostgreSQL REST API"]
        SupabasePost --> FeedUpdate["Update Realtime Comments List"]

        FormChoice -->|Social Media| SocialLinks["Open GitHub / LinkedIn / Instagram Profile"]
    end
```

---

## Running Locally

Make sure you have **Node.js** (version 20 or newer recommended) and **Git** installed on your machine.

1. **Clone this repository**
   ```bash
   git clone [https://github.com/seevaroo/Portofolio.git](https://github.com/seevaroo/Portofolio.git)
   cd Portofolio
   ```

2. **Install all dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment Variables *(Optional for Contact & Comments features)***
   Create a `.env.local` file in the project root folder and fill in the following credentials:
   ```env
   NEXT_PUBLIC_WEB3FORMS_KEY=your_web3forms_access_key
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open in your browser**
   Visit [http://localhost:3000](http://localhost:3000) to view the result.

---

## Live Demo

- **Production URL:** [`https://alvaroraka-portofolio.netlify.app/`](https://alvaroraka-portofolio.netlify.app/)

---

## Project Structure

```text
.
├── app/                # App Router configuration, main layout & global styles
├── components/         # Modular UI components (Hero, About, Portfolio, Contact, Navbar, 3D Lanyard)
├── public/             # Static assets (project images, certificates, tech icons, 3D textures)
├── scripts/            # Build & asset utility scripts
├── next.config.ts      # Next.js configuration
├── package.json        # Dependencies & scripts manifest
└── tsconfig.json       # TypeScript configuration
```

---

## Developer Contact

Created by **Alvaro Raka Pratama** — *Software Engineering*

- **GitHub:** [github.com/seevaroo](https://github.com/seevaroo)
- **LinkedIn:** [linkedin.com/in/seevaroo](https://www.linkedin.com/in/seevaroo/)
- **Instagram:** [@seevaroo](https://instagram.com/seevaroo)
