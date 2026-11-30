# Contexto del proyecto

## Propósito y límites

L'Oliva Notturna es una demo de portafolio de un restaurante italiano ficticio en Viña del Mar. No representa un negocio real ni está publicada/conectada a servicios externos. El estado funcional y la configuración local se describen en el [README](../README.md).

## Mapa de fuentes de verdad

- Producto, capacidades, setup y verificaciones: [`README.md`](../README.md).
- Límites de arquitectura, reservas y privacidad: [`ARCHITECTURE.md`](ARCHITECTURE.md) y [`PRIVACY.md`](PRIVACY.md).
- Especificación de demo: [`specs/restaurant-demo.md`](specs/restaurant-demo.md).
- Variables de entorno disponibles: [`.env.example`](../.env.example); nunca copies secretos a Markdown.
- Reglas generadas de Next.js y del proyecto: [`AGENTS.md`](../AGENTS.md).
- Última sesión: [`SESSION_HANDOFF.md`](SESSION_HANDOFF.md).

## Arquitectura y dependencias externas

Next.js App Router + TypeScript/Tailwind, Supabase para PostgreSQL/Auth/Storage y Resend para correo. El código puede revisarse sin credenciales; las reservas reales, administración y correo dependen de servicios configurados. La interfaz también genera PDF y QR.

## Hechos y precauciones

- El proyecto declara en README que es demo de portafolio, no un restaurante real.
- Los plazos y reglas de privacidad son decisiones técnicas de demostración, no asesoría ni certificación legal.
- Antes de producción se requieren validación del negocio, revisión legal, credenciales y configuración autorizada; no publicar ni conectar servicios por inferencia.
- Para rutas/convenciones de Next.js de la versión instalada, seguir el `AGENTS.md` local y leer las guías instaladas indicadas allí.
