# SITEMAP — Forge

> Mapa de pantallas, secciones y flujos de navegación de la aplicación.

---

## Estructura de navegación

```
Onboarding (primera vez)
├── /onboarding/profile          Setup perfil (nombre, nivel, objetivo)
├── /onboarding/ai               Configuración IA + API key + proveedor
└── /onboarding/demo             Sesión de prueba con tema de ejemplo
        │
        ▼
App principal
├── / (Home)
├── /training
│   ├── /training/session        Sesión activa
│   └── /training/recap          Resumen post-sesión
├── /library
│   ├── /library/new             Ingresar nuevo tema
│   ├── /library/:topicId        Detalle de tema
│   └── /library/vocab           Vocabulario manual
├── /progress
└── /settings
```

**Cmd+K** disponible en todas las pantallas para acceso rápido.

---

## Pantallas

---

### Onboarding

#### `/onboarding/profile`
**Propósito:** recoger nombre, nivel de inglés y objetivo del usuario.
**Componentes clave:** formulario de 3 campos, selector de nivel (beginner / intermediate / advanced), selector de objetivo.
**Siguiente:** `/onboarding/ai`

#### `/onboarding/ai`
**Propósito:** configurar proveedor de IA y API key.
**Componentes clave:** selector de proveedor (Anthropic / OpenAI / Google), input de API key (masked), botón de verificación de conexión.
**Estados:** idle → verifying → success / error.
**Siguiente:** `/onboarding/demo`

#### `/onboarding/demo`
**Propósito:** mostrar al usuario cómo funciona una sesión con un tema de ejemplo pregenerado.
**Componentes clave:** `ExercisePlayer` con tema demo, indicador "esto es una demo", botón para terminar y entrar a la app.
**Siguiente:** `/` (Home)

---

### Home `/`

**Propósito:** punto de entrada diario. Responde la pregunta: "¿qué hago hoy?"

**Secciones:**
- **Rutina del día:** card con duración estimada y número de conceptos pendientes. CTA principal "Empezar sesión".
- **Calentamiento:** si hay conceptos dominados pendientes de revisión de mantenimiento, se muestran como warm-up opcional.
- **Puntos débiles:** resumen compacto de los conceptos más débiles del momento.
- **Racha:** días consecutivos entrenando.
- **Estado general:** porcentaje de dominio global, skill más fuerte, skill más débil.

**Empty states:**
- Sin sesión pendiente hoy: "Tu gimnasio está en silencio. ¿Entrenas un tema libre o agregas contenido nuevo?"
- Sin temas en la biblioteca: "Aún no has agregado temas. Empieza pegando un artículo o un concepto."

---

### Training `/training`

**Propósito:** selección de modo de entrenamiento antes de iniciar sesión.

**Secciones:**
- **Modo rutina:** card con conceptos vencidos hoy, duración sugerida por la app, breakdown por tipo de ejercicio estimado.
- **Modo libre:** grid de temas activos de la biblioteca para seleccionar uno específico.
- **Gestión de acumulación:** si hay muchos conceptos vencidos (>30), muestra opción de sesión intensa vs redistribución.

---

### Session `/training/session`

**Propósito:** pantalla activa durante el entrenamiento. Es la pantalla más importante de la app.

**Flujo:**
1. Calentamiento (2-3 conceptos dominados). Indicador visual "calentando".
2. Ejercicios principales. Barra de progreso de la sesión.
3. Cada ejercicio: pregunta → respuesta del usuario → feedback.

**Componentes clave:** `ExercisePlayer` (organism).
**Controles por teclado:** teclas 1-4 para opciones, Space para revelar flashcard, Enter para confirmar, Escape para pausar.
**Indicadores:** timer (si está activado), barra de progreso, concepto actual / total.

**Feedback por ejercicio:**
- Respuesta correcta/incorrecta con explicación breve.
- Botón "Explícame más" → la IA expande en profundidad.
- Para writing: respuesta del usuario + errores marcados + versión ideal.

**Pausa:** Escape muestra overlay con opciones: continuar, terminar sesión anticipadamente, ver estadísticas parciales.

---

### Session Recap `/training/recap`

**Propósito:** resumen inmediatamente después de terminar una sesión.

**Secciones:**
- Métricas de la sesión: tiempo, ejercicios completados, % de acierto.
- Conceptos que mejoraron (intervalo aumentó).
- Nuevos puntos débiles detectados (si los hay).
- Recomendación de siguiente acción: "Tu punto débil hoy fue *past perfect*. Considera agregar este tipo de contenido a tu biblioteca."
- Input rápido para agregar un tema nuevo si el usuario quiere aprovechar el momento.

---

### Library `/library`

**Propósito:** gestión de toda la biblioteca de temas del usuario.

**Secciones:**
- **Barra de búsqueda:** busca por nombre o contenido.
- **Filtros:** por categoría (grammar / vocabulary / reading / mixed), nivel, estado (activo / archivado / dominado / vencido).
- **Colecciones:** chips horizontales para filtrar por colección. Opción de crear nueva colección.
- **Grid de temas:** `LibraryGrid` con `TopicRow`s. Cada fila muestra nombre, categoría, % dominio, fecha de próximo repaso, estado.
- **Acciones rápidas por tema:** entrenar ahora, editar, archivar, eliminar.

**Empty states:**
- Sin temas: "Tu biblioteca está vacía. Agrega tu primer tema."
- Sin resultados de búsqueda: "No encontramos temas con ese criterio."
- Sin temas en una colección: "Esta colección está vacía."

---

### New Topic `/library/new`

**Propósito:** flujo completo de ingreso de un nuevo tema.

**Pasos:**
1. **Input:** textarea para pegar texto o campo de URL. Botón "Analizar".
2. **Procesando:** indicador de progreso mientras la IA analiza el contenido.
3. **Confirmación:** `TopicConfirmationPanel` (organism) — muestra:
   - Nombre sugerido (editable)
   - Categoría detectada (editable)
   - Nivel estimado (editable)
   - Colección (selector, opcional)
   - Vocabulario extraído (lista editable)
   - Preview de 2-3 ejercicios de ejemplo que se generarán
4. **Guardado:** confirmación → tema entra a la biblioteca.

**Manejo de errores:**
- Texto en idioma incorrecto: bloquea con mensaje claro.
- URL inaccesible: error con opción de pegar el texto manualmente.
- Texto muy corto: advertencia pero permite continuar.
- Sin conexión: encola la tarea y confirma al usuario.

---

### Topic Detail `/library/:topicId`

**Propósito:** vista detallada de un tema con su historial de progreso y opciones de gestión.

**Secciones:**
- Metadatos del tema (nombre, categoría, nivel, colección).
- % de dominio general del tema.
- Lista de conceptos extraídos con su estado SRS individual.
- Historial de sesiones que incluyeron este tema.
- Imagen adjunta (si la hay, como referencia visual).
- Acciones: editar metadatos, editar contenido (con advertencia de regeneración), archivar, eliminar.

---

### Vocab Manual `/library/vocab`

**Propósito:** banco de vocabulario manual del usuario.

**Secciones:**
- Lista de palabras agregadas con su definición.
- Input para agregar nueva palabra + definición.
- Búsqueda por palabra.

---

### Progress `/progress`

**Propósito:** vista completa del historial y evolución del aprendizaje.

**Secciones:**

#### Dashboard general
- Gráfica de actividad semanal (días entrenados, ejercicios completados).
- Dominio por skill: reading / writing / vocabulary — barras comparativas.
- Curva de progreso en el tiempo (% de dominio global mes a mes).
- Racha actual y racha máxima.

#### Por skill
- Desglose de desempeño en cada tipo de ejercicio.
- Qué tipo de ejercicio tiene mayor tasa de fallo.

#### Por tema
- Lista de temas con % de dominio individual.
- Fecha de próximo repaso por tema.
- Conceptos dominados vs en progreso vs nuevos por tema.

#### Historial de sesiones
- Lista cronológica de sesiones: fecha, modo, duración, % de acierto.
- Click en una sesión → detalle completo: todos los ejercicios, respuestas, fallos.

#### Puntos débiles
- `WeakPointsPanel`: lista de conceptos débiles activos.
- Para cada uno: cuántas veces ha fallado, cuándo fue el último fallo, el tema al que pertenece.
- Conceptos resueltos (historial).

#### Resumen mensual
- Generado automáticamente al inicio de cada mes.
- Muestra: conceptos dominados en el mes, skill más fuerte, skill más débil, racha más larga, sesión más larga.

---

### Settings `/settings`

**Propósito:** configuración de la app.

**Secciones:**

#### Perfil
- Nombre, nivel declarado, objetivo.
- Nivel dinámico actual (solo lectura, calculado por la app).

#### IA + API Key
- Proveedor actual (Anthropic / OpenAI / Google).
- API key (masked, editable).
- Botón de verificar conexión.
- Selector de modelo específico (opcional).

#### Sesión
- ¿El cronómetro en multiple choice afecta el SRS? (toggle)
- Nivel de feedback por defecto (explicación breve / solo respuesta correcta).

#### Apariencia
- Modo oscuro / claro.
- Idioma de interfaz (inglés / español).

#### Datos
- Export JSON: exportar toda la biblioteca y progreso.
- Import JSON: importar un export previo.

#### Actualizaciones
- Versión actual.
- Historial de cambios (changelog).
- Botón de buscar actualizaciones.

---

## Command Palette (Cmd+K)

Accesible desde cualquier pantalla. Acciones disponibles:

**Navegación:**
- Ir a Home
- Ir a Entrenar
- Ir a Biblioteca
- Ir a Progreso
- Ir a Ajustes

**Acciones rápidas:**
- Empezar sesión de rutina
- Agregar tema nuevo
- Agregar palabra al vocab
- Ver puntos débiles
- Export JSON

**Búsqueda:**
- Buscar tema en la biblioteca (búsqueda en tiempo real)

---

## Flujos críticos

### Flujo: primera sesión
```
Onboarding profile → Onboarding AI → Onboarding demo → Home (vacío) → Library/new → Home (con rutina)
```

### Flujo: sesión diaria
```
Home → "Empezar sesión" → Session (calentamiento + ejercicios) → Recap → Home
```

### Flujo: agregar tema
```
Library → "Nuevo tema" → pegar texto/URL → IA procesa → Confirmación → Biblioteca actualizada
```

### Flujo: ausencia larga
```
Home → banner "Llevas N días sin entrenar, tienes X conceptos vencidos" → elegir: sesión intensa | redistribuir → Training
```