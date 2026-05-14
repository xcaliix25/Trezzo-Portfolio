# Architecture overview

Trezzo is structured as a multi-domain SaaS platform.

## High-level flow

User interface  
→ Vue / Vite frontend  
→ REST API  
→ Node.js backend  
→ MongoDB / PostgreSQL  
→ Realtime layer via Socket.IO

## Main domains

- Social
- Marketplace
- Digital products
- Work
- Auctions
- Courses
- Affiliate
- Messenger
- Payments / wallet
- Security

## Engineering principles

- Modular frontend views
- Modular backend routes/controllers/services
- Domain separation
- Real user flows
- Security-aware development
- Production-oriented debugging
- Portfolio-safe public showcase
