# Cheki (Dead Man's Switch) · copia de pruebas

Web app (PWA) de marca blanca que avisa a los contactos de confianza si una persona deja de confirmar que está bien. Es el proyecto de la práctica grupal de Comunidad UX UI (sept. a nov. de 2026): un encargo real, en un equipo de 10 personas de 5 países.

Este repositorio es mi copia de pruebas. Tiene el código del equipo conectado a mis propios servicios, para probar el flujo de punta a punta con correos reales.

## Mi parte

- Construí con IA (vibe coding) todo el lado de quien emite: contactos, aviso, encender y apagar, e inicio.
- 12 pull requests mezclados en el repositorio del equipo: [CUXUI/practica-Dead-Mans-Switch-mvp](https://github.com/CUXUI/practica-Dead-Mans-Switch-mvp) (el #4 y del #12 al #22).

## Cómo funciona

1. La persona elige hasta 5 contactos de confianza. Cada uno acepta por correo, sin instalar nada.
2. Activa el aviso y confirma que está bien con un toque.
3. Si deja de confirmar, el servidor avisa a los contactos de uno en uno, por notificación y por correo.

## Tecnología

Next.js, React y TypeScript. Supabase (cuentas y base de datos), Resend (correo), Upstash QStash (avisos programados), Web Push (notificaciones) y Vercel (despliegue).

## Puesta en marcha

1. `npm install`
2. Copiar `.env.example` a `.env.local` y completar los valores.
3. Aplicar las migraciones de `supabase/migrations` en Supabase.
4. `npm run dev` y abrir http://localhost:3000

## Estado

Proyecto de práctica, sin usuarios reales. No es un producto en producción.
