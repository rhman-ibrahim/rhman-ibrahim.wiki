# Chat

## What is Chat

**Chat** is a real-time messaging platform built with **Django Channels** and **React**, designed to support both **1:1 conversations** and **group discussions** with structured threading.  
It powers instant communication between users while maintaining a scalable backend capable of handling multiple concurrent connections and persistent chat histories.

Built with flexibility in mind, **Chat** serves as the communication layer for platforms that require **direct messaging**, **open discussions**, or **community-style threads** — all in one architecture.

---

## Core Features

- **1:1 Direct Messaging**  
  Secure, private, and persistent one-to-one conversations with message delivery tracking.

- **Group Chats**  
  Create and manage chat rooms or teams, with real-time synchronization for all members.

- **Threaded Discussions (MPTT)**  
  Uses **Modified Preorder Tree Traversal (MPTT)** to structure open discussion threads with nested replies.

- **WebSocket Communication**  
  Real-time event handling powered by **Django Channels** — no refresh needed.

- **Read Receipts & Typing Indicators**  
  Instant feedback for message status and active participants.

- **File & Media Sharing**  
  Supports attachments, images, and document sharing with secure upload and preview handling.

- **User Presence System**  
  Displays online/offline states and last activity timestamps.

- **Search & Filters**  
  Quickly locate messages, users, or threads using full-text search capabilities.

- **Notifications**  
  Push and in-app notifications for new messages, mentions, and replies.

- **Role & Access Integration**  
  Connected with **Identity** to enforce permissions and visibility across channels.

---

## How it was built

**Chat** combines the real-time capabilities of **Django Channels** with the reactivity of **React** to deliver a seamless messaging experience.

- **Frameworks:** Django + Django REST Framework for API logic, Channels for WebSockets, React for the client interface  
- **Database:** PostgreSQL for relational data, with MPTT models for threaded discussions  
- **Real-Time Layer:** Redis for channel layers and message broadcasting  
- **Authentication:** Integrated with **Identity** using JWT and WebSocket authentication middleware  
- **Frontend:** React + WebSocket client for real-time event streaming and UI updates  
- **Deployment:** Configured for scalable environments with Redis, Daphne, and Nginx  
- **Documentation:** Detailed schema documentation and WebSocket event reference

---

## Why it was built

In modern web systems, communication is a core layer — not an afterthought.  
**Chat** was built to provide a **unified, reusable, and extensible** messaging engine for projects that need private chats, group collaboration, or forum-style discussions.

Its MPTT-based architecture allows discussions to branch naturally, while Django Channels ensures smooth and reliable real-time performance — even under high concurrency.

---

> _“Chat connects people, threads ideas, and keeps every message flowing in real time.”_