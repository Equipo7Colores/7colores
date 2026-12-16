# Contexto del Proyecto: Siete Colores — Equipo Terapéutico

Documento de instrucciones, contexto y bitácora técnica de desarrollo para Antigravity / Gemini CLI.

---

## 1. Descripción General
- **Cliente:** Siete Colores - Equipo Terapéutico.
- **Rubro:** Espacio interdisciplinario de salud, neurodesarrollo y clínica para infancias, jóvenes y adultos.
- **Sede Física:** Joaquín V. González 1061, Burzaco, Almirante Brown, Prov. de Buenos Aires.
- **Tecnología:** HTML5 semántico, CSS3 compilado (Tailwind tokens), JavaScript nativo (cero dependencias externas, sin CDNs pesados).
- **Dominio Oficial en Producción:** [https://equipo7colores.com.ar/](https://equipo7colores.com.ar/) *(Vercel: `https://7colores.vercel.app/`)*
- **Repositorio Oficial en GitHub:** [https://github.com/Equipo7Colores/7colores.git](https://github.com/Equipo7Colores/7colores.git) (rama `main`).
- **Contacto Oficial Centralizado:** WhatsApp `+54 9 11 7350-1111` (`https://wa.me/5491173501111`).
- **Canal Oficial de YouTube:** [@equipo7colores](https://www.youtube.com/@equipo7colores) (`https://www.youtube.com/@equipo7colores`).
- **Atribución en Footer:** [GermyCode](https://germycode.com.ar).

---

## 2. Idioma y Reglas de Interacción
- **Idioma:** Responder siempre en **castellano / español**.
- **Entorno de ejecución:** Compatible tanto con Linux como con Windows.
- **Canalización de Consultas:** Todas las consultas y turnos del sitio se canalizan exclusivamente al número central oficial (`+54 9 11 7350-1111`). Las tarjetas profesionales no deben mostrar teléfonos particulares ni enlaces directos individuales.

---

## 3. Estructura de Archivos
- `index.html`: Landing page institucional completa (navegación híbrida desktop/app móvil, formulario de admisión a WhatsApp, schema.org `MedicalClinic`).
- `estilos.css`: Sistema de diseño con tokens CSS y utilidades base compiladas.
- `assets/`: Imágenes de alta calidad en WebP/JPG (fotos de profesionales, fachada, salas y OG image).
- `README.md`: Documentación interna del proyecto y guía de reemplazo de assets.
- `.gitignore`: Filtro de temporales y archivos de sistema.

---

## 4. Equipo Profesional Acreditado (`#equipo`)
1. **Lic. Adriana Griselda Rotela** — Coordinadora / Terapista Ocupacional
   - M.N. 970 | M.P. 100802
2. **Lic. Mónica Susana Belottini** — Terapista Ocupacional / Estimulación Temprana
   - M.N. 1166 | M.P. 762 (Integración Sensorial, Floortime, CAA, Neurodesarrollo)
3. **Lic. Jimena Viviana Delmoral Juárez** — Lic. en Psicología (UBA) · Prof. de Educación Especial en Discapacidad Intelectual · Prof. de Educación Física
   - M.P. 74237 · Docente de educación terciaria y universitaria
4. **Lic. María Eugenia Martín** — Licenciada en Psicopedagogía
   - M.P. 259.292 (Dificultades Específicas del Aprendizaje DEA, Evaluación y Clínica Infanto-Juvenil)
5. **Prof. Matías Ezequiel Mendoza ("Caqui")** — Profesor Nacional de Educación Física
   - Actividad Física Adaptada & Salud Motriz (Docente Terciario en Actividad Física Adaptada, +10 años de trayectoria)
6. **Lic. Vanesa Soledad Paz** — Licenciada en Psicología
   - M.P. 73.006 (Psicología Clínica, Regulación Emocional y Orientación Familiar)
7. **Lic. Gabriela Bernardette Colamarino** — Licenciada en Psicopedagogía
   - Psicopedagogía Clínica, Evaluación y Acompañamiento Escolar *(matrícula pendiente de carga)*

### Estándar de Visualización de Matrículas (M.N. / M.P.)
- **Fichas y tarjetas visuales:** Usar siempre mayúsculas y puntos (`M.N.` y `M.P.`) separadas por barra `|` (ej: `M.N. 12.345 | M.P. 67.890`).
- **Accesibilidad y SEO:** Implementar con etiqueta semántica `<abbr title="Matrícula Nacional">M.N.</abbr>` y `<abbr title="Matrícula Provincial">M.P.</abbr>`.
- **Cero saturación administrativa:** No incluir números de registros internos (RNP, CUIT, códigos de prestador) en tarjetas públicas; alcanzan y sobran M.N./M.P. para generar confianza y posicionamiento.
- **Textos institucionales:** Utilizar la redacción natural completa (*"Matrícula Nacional y Matrícula Provincial habilitante"*) en secciones de cobertura, reintegros y cabecera de equipo para reforzar palabras clave completas.

---

## 5. Especialidades Habilitadas (`#especialidades`)
1. Terapia Ocupacional & Integración Sensorial
2. Psicopedagogía Clínica
3. Psicología Clínica (Infanto-Juvenil y Adultos)
4. Fonoaudiología & Comunicación (SAAC)
5. Psicomotricidad & Neurodesarrollo
6. Estimulación Temprana (0 a 3 años)
7. Actividad Física Adaptada & Salud Motriz
8. Habilidades Sociales & Grupos Terapéuticos
9. Apoyo a la Integración Escolar (DAI / APND)

---

## 6. Flujo de Publicación
Al realizar modificaciones en `/home/german/proyectos/sietecolores`:
```bash
git add .
git commit -m "Descripción clara del cambio"
git push origin main
```
Vercel compila y despliega en segundos en `https://7colores.vercel.app/`.
---

## Flujo Híbrido (PC Local + GitHub Codespaces)

Este repositorio está preparado para trabajarse de forma indistinta desde la **PC local** o desde **GitHub Codespaces** usando la extensión oficial de **Google Antigravity**.

### Protocolo de sesión
- **Al iniciar sesión** (cuando el usuario diga *"retomar"*, *"retomar sesión"* o similar):
  1. Verificar `git status` y sincronizar con `git pull --ff-only`.
  2. Leer `ESTADO.md` en la raíz del repositorio.
  3. Resumir brevemente en qué punto quedó el trabajo y proponer el primer paso pendiente.
- **Al finalizar o cambiar de máquina** (cuando el usuario diga *"handoff"*, *"cerrar sesión"* o similar):
  1. Actualizar `ESTADO.md` con la fecha, entorno usado, rama, resumen de cambios realizados, próximos pasos y posibles bloqueos.
  2. Revisar `git status` para confirmar que no queden archivos sin guardar ni temporales.
  3. Preparar o ejecutar `git add`, `git commit` y `git push` para dejar el repo sincronizado.

### Seguridad
- **Nunca** escribir contraseñas, API keys, tokens ni datos privados sensibles en `GEMINI.md` ni en `ESTADO.md`.
