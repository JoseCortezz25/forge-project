# PRD — Forge

> Gimnasio mental para aprender inglés. Entrena tus habilidades de reading, writing y vocabulario mediante ejercicios variados y repetición espaciada granular.

---

## 1. Visión del producto

Forge es una aplicación desktop (Electron) que funciona como un gimnasio mental para aprender inglés. El usuario ingresa sus propios temas —textos, artículos, conceptos— y la app genera ejercicios variados para practicarlos. Un sistema de repetición espaciada granular rastrea el dominio de cada concepto individual y orquesta sesiones de entrenamiento adaptativas.

**Metáfora de producto:** el lenguaje usa terminología fitness ("rutina", "sesión", "músculo débil", "calentamiento") pero el diseño es moderno y minimalista.

**Filosofía:** sin temas predefinidos, sin currículo impuesto. El usuario controla qué aprende. La app controla cuándo y cómo lo repasa.

---

## 2. Público objetivo

- **Versión inicial:** herramienta personal para el autor.
- **Versión pública:** adultos que aprenden inglés de forma autónoma, con nivel intermedio o avanzado, que prefieren practicar con contenido propio en lugar de cursos predefinidos.
- **Arquitectura:** local-first, lista para escalar a multiusuario con nube.

---

## 3. Problema que resuelve

Las apps de aprendizaje de idiomas existentes (Duolingo, Quizlet, Anki) tienen uno o más de estos problemas:

- Currículo predefinido que no se adapta al contenido que el usuario consume.
- Repetición espaciada a nivel de tema, no de concepto individual.
- Sin corrección profunda de producción escrita.
- Sin variedad real de ejercicios: siempre el mismo formato.
- Sin contexto del perfil del usuario para adaptar la dificultad.

Forge resuelve los cinco.

---

## 4. Plataforma y stack

| Capa | Tecnología |
|------|-----------|
| Desktop | Electron |
| UI | React 19 + TypeScript |
| Estilos | Tailwind CSS |
| Animaciones | Motion |
| Estado global | Zustand |
| Base de datos | SQLite (local-first) |
| IA | Vercel AI SDK (API key del usuario, proveedor configurable) |
| Arquitectura UI | Atomic Design |
| Arquitectura app | Feature-based |

---

## 5. Features principales

### 5.1 Ingreso de temas

- El usuario pega texto libre, escribe un concepto o pega una URL.
- La IA procesa el contenido y extrae automáticamente: nombre sugerido, nivel estimado, categoría, vocabulario relevante al tema.
- El usuario revisa en una pantalla de confirmación, puede editar metadatos, y ve un preview de los ejercicios que se generarán.
- Si el contenido está en un idioma incorrecto, la app bloquea con explicación. Si es muy corto, advierte pero permite continuar.
- El contenido pasa a una cola offline si no hay conexión y se procesa automáticamente al recuperarla.
- Sin límite de longitud de contenido.

### 5.2 Biblioteca

- Lista de todos los temas con filtros por categoría, nivel y estado (dominado / en progreso / vencido).
- Búsqueda por nombre o contenido.
- Colecciones: agrupaciones manuales de temas ("Business English", "Phrasal verbs").
- Acciones por tema: editar metadatos, editar contenido (regenera ejercicios), archivar, eliminar.
- Archivar preserva todo el historial de progreso. Eliminar es irreversible con confirmación explícita.
- Vocabulario manual: el usuario puede agregar palabras con su propia definición, independiente de un tema.
- Imágenes adjuntables como referencia visual (no procesadas por IA).

### 5.3 Sesión de entrenamiento

**Modos:**
- **Rutina automática:** la app decide qué conceptos entrenar según el sistema SRS. Muestra la duración sugerida basada en pendientes.
- **Libre:** el usuario elige un tema específico y entrena sobre él.

**Flujo de sesión:**
1. Calentamiento: 2-3 conceptos dominados (intervalo >90 días) como warm-up.
2. Ejercicios principales: mezcla variada según los conceptos pendientes del día.
3. Resumen post-sesión: ejercicios realizados, fallos, conceptos marcados como débiles, recomendación de siguiente acción.

**Tipos de ejercicio:**
- Flashcard con escala de 4 niveles (Fácil / Bien / Difícil / Bloqueado) + flip animation + teclado.
- Multiple choice tipo Kahoot (4 opciones, teclas 1-2-3-4, cronómetro configurable).
- Fill-in-the-blank (uno o varios huecos en una oración).
- Traducción bidireccional EN→ES y ES→EN, alternada.
- Comprensión lectora (preguntas sobre el texto ingresado).
- Writing abierto: respuesta libre con corrección por IA — errores marcados + versión ideal sugerida.
- Corrección de errores: oración con fallo intencional que el usuario debe corregir.
- Reescritura: reescribir una oración con sinónimos o en otro tiempo verbal.

**Variedad garantizada:** la app nunca repite el mismo tipo de ejercicio dos veces seguidas sobre el mismo concepto.

**Duración:** la app sugiere la duración según los pendientes. Techo de 45 minutos por sesión. Si hay demasiados conceptos vencidos, redistribuye los menos urgentes a días siguientes.

### 5.4 Sistema de repetición espaciada (SRS)

- Granular por concepto individual, no por tema completo.
- Adaptativo: el intervalo cambia según el desempeño en cada respuesta.
- Escala de 4 niveles en flashcards mapea directamente al ajuste del intervalo.
- La velocidad de respuesta en ejercicios tipo Kahoot afecta el intervalo (configurable en settings).
- Cuando un concepto se falla repetidamente: intervalo se acorta + la app cambia el tipo de ejercicio para atacar desde otro ángulo + el concepto aparece en el panel de puntos débiles.
- Conceptos dominados (intervalo muy largo, historial de aciertos sostenido): pasan a modo mantenimiento (cada 90 días) y aparecen como calentamiento al inicio de sesión.
- IA genera un banco de ejercicios por concepto guardado localmente (offline). Con conexión, regenera periódicamente para evitar memorización de respuestas.

### 5.5 Manejo de ausencias

Cuando el usuario no ha abierto Forge por varios días y tiene conceptos acumulados:
- La app calcula cuántos conceptos vencidos hay.
- Ofrece dos opciones: sesión intensa de recuperación hoy, o redistribuir los pendientes en los próximos N días.
- Nunca muestra una cantidad abrumadora sin darle al usuario control sobre cómo gestionarla.

### 5.6 Perfil de usuario

- Nombre, nivel declarado de inglés, objetivo principal (ej: "mejorar escritura para trabajo").
- El nivel es dinámico: la app lo ajusta automáticamente según el desempeño real a lo largo del tiempo.
- El nivel dinámico afecta cómo la IA genera ejercicios: dificultad de vocabulario, complejidad gramatical, tipo de instrucciones.
- La IA también considera el historial de errores frecuentes al generar ejercicios nuevos.
- Primera vez: onboarding de 3-4 preguntas (nombre, nivel, objetivo) seguido de una sesión de prueba con tema de ejemplo.

### 5.7 Dashboard de progreso

- **Home:** rutina del día visible de inmediato + resumen rápido (racha, conceptos vencidos hoy, estado general).
- **Dashboard:** actividad semanal, dominio por skill (reading / writing / vocab), curva de progreso en el tiempo.
- **Por tema:** porcentaje de dominio por tema, fecha de próximo repaso.
- **Puntos débiles:** panel con los conceptos que se fallan consistentemente. Visible y actualizado en tiempo real.
- **Historial detallado:** cada sesión con ejercicios, respuestas, fallos, evolución de dominio por concepto.
- **Resumen mensual:** tipo Wrapped — cuántos conceptos dominados, skill más fuerte, punto más débil del mes.
- **Hitos discretos:** notificaciones in-app cuando se alcanza un logro ("Dominaste 50 conceptos").

### 5.8 Feedback en ejercicios

- Por defecto: respuesta correcta + explicación breve ("Se usa *were* porque es subjuntivo").
- Botón "Explícame más": la IA expande la explicación en profundidad sobre ese concepto en el momento.
- En writing: respuesta del usuario + errores marcados + versión ideal sugerida por la IA.

### 5.9 UX y accesibilidad

- **Command palette (Cmd+K):** acceso rápido a cualquier sección o acción desde cualquier pantalla.
- **Keyboard-first:** toda la app es navegable por teclado. Durante sesiones, las respuestas tienen teclas asignadas.
- **Empty states con personalidad:** cada estado vacío tiene un mensaje contextual con el tono de Forge + acción sugerida.
- **Modo oscuro por defecto**, opción a claro en settings.
- **Idioma de interfaz en inglés** por defecto, con opción a español en settings.
- **Actualizaciones:** notificación discreta con changelog. El usuario decide cuándo instalar.
- **Desinstalación:** los datos sobreviven en carpeta del sistema. Al desinstalar, Forge ofrece export JSON automático.

### 5.10 Datos y privacidad

- **Local-first:** todo vive en SQLite local. Sin servidores propios.
- **Export/Import JSON:** el usuario puede exportar e importar toda su biblioteca y progreso en cualquier momento.
- **API key propia:** el usuario aporta su clave de IA (Claude, OpenAI, Gemini, etc. vía Vercel AI SDK). Forge no toca ni almacena la clave en servidores externos.
- **Monetización:** gratuito.

---

## 6. Reglas de negocio clave

1. Nunca mostrar el mismo tipo de ejercicio dos veces seguidas sobre el mismo concepto.
2. El techo de sesión es 45 minutos. Los conceptos que no caben se redistribuyen, no se descartan.
3. Un concepto "dominado" nunca desaparece del sistema: pasa a modo mantenimiento cada 90 días.
4. La dificultad de los ejercicios sobre un tema sube progresivamente con cada sesión.
5. El nivel dinámico del usuario nunca baja repentinamente: sube gradualmente y baja solo con evidencia sostenida.
6. La cola offline procesa las tareas en orden de creación cuando se recupera la conexión.

---

## 7. Criterios de éxito (v1)

- El usuario puede ingresar un tema y recibir ejercicios variados en menos de 30 segundos.
- Una sesión completa de rutina diaria toma entre 10 y 45 minutos.
- El sistema SRS notifica correctamente los conceptos vencidos sin acumular deuda infinita.
- El writing abierto produce correcciones útiles y comprensibles en menos de 5 segundos.
- El export/import JSON preserva el 100% del historial de progreso.

---

## 8. Fuera de alcance (v1)

- Speaking y listening.
- Modo estudio previo al quiz (v2).
- Sincronización en nube (v2).
- Features sociales o compartir colecciones.
- Metas explícitas con fecha límite.
- Notificaciones push del sistema operativo.
- Soporte para imágenes con OCR.