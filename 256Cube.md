# 256Cube

## What is 256Cube

**256Cube** is an anonymous, text-based social platform where every user is identified not by a username — but by a **color**. Upon signup, a unique hex code (e.g., `#7f1734`) is assigned, representing both your **identity** and **presence** within a vast cube of color possibilities.  

The name **256Cube** reflects the mathematical beauty behind this idea:

> Each color channel (Red, Green, Blue) holds 256 levels — forming a 256³ color cube of 16,777,216 unique identities.  

Inside 256Cube, users can **post**, **comment**, and **chat** freely, building a space defined by ideas, not names.

---

## How was it built

256Cube is powered by a **Django + Django REST Framework** backend and a **React** frontend.

- **Backend (Django + DRF):**  
  Handles authentication, color assignment, and API endpoints for posts, comments, and real-time chat events.  

- **Frontend (React):**  
  Delivers a minimal, distraction-free interface focused on interaction and color expression.  

- **Database:** PostgreSQL for relational data, with Redis handling caching and chat sessions.  

- **Deployment:** Designed for scalability using **Render** (backend) and **Vercel** (frontend).  

---

## Why was it built

256Cube began as part of the **Web Aspects 256** blog — a journey of learning full-stack web development from scratch, without a computer science background.  
The project embodies what that journey stands for: **open source, experimentation, and understanding every layer** of modern web architecture.  

It’s not just a platform — it’s a symbol of curiosity.  
Every user is a **color**, every post a **shade of thought**, and every interaction a **blend in the cube**.

---

> _“In 256Cube, identity is not what you call yourself, but what color you bring to the space.”_