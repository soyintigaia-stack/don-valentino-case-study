# Don Valentino Eventos — Case Study

Plataforma web completa construida para un salón de eventos en Ushuaia, Argentina.

**Ver case study:** https://claude.ai/code/artifact/41426c13-bfbc-4697-aa97-060e77f22ce6

**Ver sitio en producción:** https://donvalentinoeventos.com

---

## Lo que se construyó

- Entradas digitales con QR y escáner en puerta
- Concurso "Mi Fiesta Soñada de 15" con wizard de inscripción y kanban de estados
- Verificación distribuida para 12 colaboradores con links únicos sin login
- Votación pública con deduplicación por IP (`UNIQUE(participacionId, ip)`)
- Puntaje compuesto: seguidores verificados + votos del público
- Analytics de tráfico propio: página, ciudad, dispositivo y origen del canal
- Sistema de roles: Admin / Scanner / Colaborador
- Homepage con banner de votación con activación automática por ventana temporal

## Stack

Next.js 15 · TypeScript · Tailwind CSS · Supabase · Vercel · Auth.js

---

*Soledad Cardoni — Diseño, Desarrollo y Producto · 2026*
