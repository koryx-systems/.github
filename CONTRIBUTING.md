# Guía de Contribución e Ingeniería — Koryx Systems

Este documento resume las reglas operativas estándar para cualquier repositorio alojado en la organización **`koryx-systems`**.

---

## 1. Flujo de Trabajo en Git y Pull Requests

1. **Nunca hagas `git push` directo a `main`.**
2. Crea una rama descriptiva desde `main` antes de editar:
   - `feat/<tema>` para nuevas funcionalidades
   - `fix/<tema>` para correcciones
   - `docs/<tema>` o `chore/<tema>` para documentación y mantenimiento
3. Usa **Conventional Commits** claros y atómicos (`feat(...)`, `fix(...)`, `refactor(...)`, `docs(...)`, `chore(...)`).
4. Abre un **Pull Request** hacia `main` y solicita la **aprobación de al menos otro socio** antes de hacer merge.

---

## 2. Seguridad y Datos de Clientes

- **Prohibido subir credenciales:** Ningún `.env`, `secrets.toml`, llave de API (Mercado Pago, OpenAI, Earth Engine, Supabase, Google OAuth, etc.), contraseña de BD ni datos personales/fiscales reales de clientes debe entrar a Git o prompts externos de IA.
- Toda credencial se maneja por variables de entorno y plantillas `.env.example` con valores ficticios.
- Cualquier cambio con código asistido por IA debe auditarse manualmente antes de abrir el PR (sin código muerto, librerías inexistentes ni fallos de seguridad como XSS, SQLi o rutas sin autenticación).

---

## 3. Stack Base y Skills del Equipo

- **Stack estándar:** Web/SaaS (`Next.js`, `FastAPI`, `PostgreSQL` / `SQLite`), Móvil/Escritorio (`Flutter`, `Dart`), sitio corporativo (`React`, `Vite`, `Tailwind CSS`, `Cloudflare`).
- **Skills e instrucciones IA:** Todos los integrantes deben mantener sincronizado el kit oficial en [`koryx-systems/koryx-skills`](https://github.com/koryx-systems/koryx-skills) y respetar las reglas locales definidas en el archivo `AGENTS.md` de cada repositorio.
- **Verificación antes de entregar:** Ningún PR debe marcarse listo sin haber pasado linter, build y pruebas del proyecto.
