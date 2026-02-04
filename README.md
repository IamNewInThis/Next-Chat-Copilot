# Next Chat Copilot

Una aplicación de chat moderna construida con Next.js 15, React 19 y Supabase.

## 🚀 Características

- 💬 Chat en tiempo real
- 🔐 Autenticación con Supabase
- 🎨 UI moderna con Tailwind CSS
- ⚡ Optimizado con Next.js 15
- 📱 Diseño responsive

## 📋 Requisitos previos

- Node.js 20.x o superior
- npm, yarn, pnpm o bun
- Cuenta de Supabase

## 🛠️ Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/IamNewInThis/Next-Chat-Copilot.git
cd Next-Chat-Copilot
```

2. Instala las dependencias:
```bash
npm install
```

3. Configura las variables de entorno:
```bash
cp .env.example .env
```
Edita `.env` y añade tus credenciales de Supabase.

## ⚙️ Configuración del .env

Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:

```env
NEXT_PUBLIC_SUPABASE_URL=tu_url_de_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu_clave_anonima_de_supabase
```

### Cómo obtener las credenciales de Supabase:

1. Accede a tu [Dashboard de Supabase](https://app.supabase.com)
2. Selecciona tu proyecto o crea uno nuevo
3. Ve a **Settings** → **API**
4. Copia los siguientes valores:
   - **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - **Project API key (anon public)** → `NEXT_PUBLIC_SUPABASE_ANON_KEY`

> ⚠️ **Importante:** Nunca subas el archivo `.env` a tu repositorio. Asegúrate de que esté incluido en `.gitignore`.

## Getting Started

Inicia el servidor de desarrollo:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## 🏗️ Estructura del proyecto

```
src/
├── app/                    # Rutas de Next.js App Router
│   ├── chat/              # Páginas de chat
│   ├── login/             # Autenticación
│   ├── register/          # Registro
│   └── settings/          # Configuración
├── components/            # Componentes React
│   ├── chat/             # Componentes del chat
│   ├── layout/           # Componentes de layout
│   ├── login/            # Componentes de autenticación
│   └── settings/         # Componentes de configuración
├── lib/                  # Utilidades
└── services/             # Servicios (auth, chat)
```

## 🧪 Scripts disponibles

```bash
npm run dev      # Inicia el servidor de desarrollo
npm run build    # Construye la aplicación para producción
npm run start    # Inicia el servidor de producción
npm run lint     # Ejecuta el linter
```

## 📚 Tecnologías

- **Framework:** [Next.js 15](https://nextjs.org)
- **UI:** [React 19](https://react.dev)
- **Estilos:** [Tailwind CSS 4](https://tailwindcss.com)
- **Base de datos:** [Supabase](https://supabase.com)
- **TypeScript:** Soporte completo
- **Iconos:** [React Icons](https://react-icons.github.io/react-icons)

## 📖 Learn More

Para aprender más sobre las tecnologías utilizadas:

- [Documentación de Next.js](https://nextjs.org/docs)
- [Tutorial interactivo de Next.js](https://nextjs.org/learn)
- [Documentación de Supabase](https://supabase.com/docs)
- [Documentación de React](https://react.dev)
- [Documentación de Tailwind CSS](https://tailwindcss.com/docs)

## 🚀 Deploy on Vercel

La forma más fácil de desplegar tu aplicación Next.js es usar la [Plataforma Vercel](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme).

Consulta la [documentación de despliegue de Next.js](https://nextjs.org/docs/app/building-your-application/deploying) para más detalles.
