# Actualizaciones del paquete

**Para el director:** cuando Rafael avise que hay versión nueva, dígale a su
asistente: *"actualiza el paquete claude-director"*. Él descarga lo nuevo, lee
este archivo y aplica los cambios.

**Para Claude (instrucción obligatoria):** al pedirte actualizar: (1) haz
`git pull` en la carpeta del paquete, (2) lee este archivo completo, (3)
**RE-APLICA los archivos cambiados** — vuelve a copiar `CLAUDE.md` y `skills/`
a tu configuración (`~/.claude/`) integrando sin perder las "Preferencias del
director" ni los "Datos de esta instalación" — y (4) confirma al director en 3
líneas qué cambió. "Ya lo leí antes" NO es válido: leído no es instalado. La
versión instalada se anota en tus reglas de la casa, sección "Datos de esta
instalación"; si es menor que la de aquí, aplica todo lo que falte.

## v1.3 — 2026-08-23 · Taller y terminales

- **Guía 09**: el modelo "una máquina potente trabaja, las demás la miran":
  Control remoto desde laptop/tablet/todo-en-uno, qué vive en el disco del
  taller, qué va a Drive (finales) y qué se consulta en el OneDrive de la
  empresa (solo lectura); un maestro en un solo sitio; el único momento que
  exige estar frente al taller (autorizaciones en el navegador).
- **Guía 09**: tres reglas de seguridad — ninguna contraseña en ningún chat,
  nada de la empresa en asistentes gratuitos, una cuenta por persona — y los
  dos caminos cuando el equipo crezca (asiento por persona o pago por consumo).
- **CLAUDE.md**: si el director pega una contraseña en el chat, el asistente
  no la usa, le pide escribirla en el servicio y cambiarla.
- **`.githooks/pre-push`**: filtro que bloquea subir al repositorio cualquier
  texto de una lista privada de nombres (`~/.claude/private/patrones-empresa.txt`,
  fuera del repo). La skill `sincroniza` lo activa con `core.hooksPath`.

---

## v1.9 — 2026-07-23 · Limpieza de datos sensibles

- Revisión completa del repositorio (archivos e historial de commits) en
  busca de nombres de empresas o del director y enlaces privados. Se
  encontró y corrigió una única mención: el nombre real del director usado
  como ejemplo en `EMPEZAR_AQUI.md`, reemplazado por un ejemplo genérico. No
  se encontraron enlaces privados de Drive ni otros datos sensibles.

## v1.8 — 2026-07-23 · Una sola secuencia de arranque, escrita una vez

- **CLAUDE.md**: nueva sección "Secuencia de arranque de CUALQUIER sesión" —
  el orden único de lectura (identidad local → Despacho en Drive si falta →
  software en GitHub → trabajo vivo en Drive → nunca cruzar capas). Antes esta
  lógica estaba repartida y repetida entre `EMPEZAR_AQUI.md` y la skill
  `sincroniza`, con riesgo de que se desalinearan con el tiempo.
- **Skill `sincroniza`**: simplificada para apuntar a esa secuencia única en
  vez de duplicarla.
- Aclaración de fondo: GitHub personal guarda el SOFTWARE (reglas, skills,
  versiones) — no el trabajo diario. El trabajo diario (pendientes, bitácora)
  vive siempre en el Despacho de Drive, con su propio versionado automático.

## v1.7 — 2026-07-23 · Cada máquina responde por sí misma

- **Corrección de campo (encontrada en la laptop del director)**: una laptop
  nueva le dijo al director "todo está instalado" citando una línea de la
  bitácora que en realidad hablaba del todo-en-uno de la otra oficina. El
  Despacho es compartido entre máquinas; el estado de instalación NO.
- **CLAUDE.md**: nueva regla — una línea de `BITACORA.md` nunca es prueba de
  que algo está instalado en ESTA máquina; solo cuenta lo que se verifique
  físicamente en este disco. Cada línea de bitácora ahora se etiqueta con el
  nombre de la máquina que la escribió (`[Todo-en-uno oficina] ...`).
- **EMPEZAR_AQUI y skill `sincroniza`**: preguntan/anotan el nombre de cada
  máquina y refuerzan que el estado local nunca se asume desde el Despacho.

## v1.6 — 2026-07-23 · Los números se listan, no se cuentan

- **Corrección de campo (encontrada en la laptop del director)**: la bitácora
  registró "instalé 9 skills" sin nombrarlas — y el número ni siquiera era
  correcto (son 10). Un resumen sin lista verificable es una cifra inventada.
- **CLAUDE.md**: nueva regla — toda instalación o copia de archivos se
  confirma LISTANDO la carpeta real de destino y nombrando cada elemento, en
  el chat y en `BITACORA.md`. Un conteo sin nombres no es una respuesta válida.
- **EMPEZAR_AQUI PARTE 1**: exige listar `~/.claude/skills/` de verdad al
  terminar, no recitar de memoria.

## v1.5 — 2026-07-23 · Nunca te quedes buscando

- **Corrección de campo (encontrada en la laptop del director)**: la skill
  `sincroniza` se quedaba escaneando TODO el Google Drive buscando el Despacho,
  sin terminar nunca, porque no había una ubicación fija ni un límite de
  intentos. Corregido: el Despacho ahora vive SIEMPRE en la raíz de "Mi
  unidad" (nunca dentro de otra carpeta), y toda búsqueda es de un solo intento
  dirigido — si no da resultado, se pregunta al director en vez de seguir
  buscando.
- **CLAUDE.md**: nueva regla dura "nunca te quedes buscando indefinidamente",
  aplicable a cualquier búsqueda (correo, Drive, disco), no solo al Despacho.
- **Guía 08**: agrega la frase de rescate si esto llega a pasar — "para de
  buscar, pregúntame la dirección directamente".

## v1.4 — 2026-07-23 · Su propia copia, no la de Rafael

- **EMPEZAR_AQUI (nueva PARTE 0)**: lo primero que hace la instalación es
  crear la copia PERSONAL del director en SU cuenta de GitHub, con el nombre
  que él elija — deja de depender de la cuenta de Rafael y de llamarse
  "claude-director".
- **`Despacho/CONFIG.md`**: guarda la dirección de esa copia personal dentro
  del Despacho (en Drive), para que cualquier máquina la encuentre sola.
- **Skill `sincroniza` actualizada**: ahora busca la dirección en las reglas de
  la casa y, si no está, en `Despacho/CONFIG.md` — nunca asume un nombre fijo.
- **La frase única cambia** a: "Sincroniza mi oficina con mi repositorio
  personal de GitHub" (ya no menciona "claude-director").
- **Corrección de revisor**: la copia personal se crea como repositorio NUEVO
  y separado (nunca un "fork" visible que quede ligado a la cuenta de
  Rafael) — con nombre y visibilidad (recomendado privada) elegidos por el
  director. PARTE 0 ahora también revisa primero si ya existe una copia antes
  de crear otra, y avisa que en ese paso aparecerán ventanas de aprobación de
  terminal (no solo de navegador). Guía 02 actualizada para reflejar el
  Despacho real (4 archivos + `cierres`, en Drive).

## v1.3 — 2026-07-23 · Una frase para todas las máquinas

- **Skill `sincroniza`**: detecta el estado real de CADA máquina desde sus
  archivos (no de memoria) — clona el paquete si es la primera vez ahí,
  actualiza si ya existía, y verifica que el espejo (Despacho + conectores)
  quede igual que en las demás.
- **Guía 08**: la frase única — "Sincroniza mi oficina con mi repositorio
  claude-director" — sirve igual en una máquina nueva que en una ya montada.

## v1.2 — 2026-07-23 · Colaboración sin frenos

- **CLAUDE.md**: nueva sección "Colabora, no frenes" — decir exactamente qué
  aprobar en vez de detenerse; la defensa anti-inyección no es excusa para no
  trabajar; ámbito de UNA carpeta en operaciones masivas; chequeo de trabajo a
  medias antes de "ejecuta/continúa"; revisar lo ya conectado antes de cambiar.
- **Guía 01**: qué hacer cuando Claude pide permiso, y qué es (y cuándo usar)
  el modo "omitir permisos".
- **Skill `ordenar`**: limpieza por antigüedad ("archivos de más de un año")
  moviendo a `_Archivo`, nunca eliminando.

## v1.1 — 2026-07-23 · Oficina espejo

- Despacho en Google Drive (visible desde todos los aparatos), guía 07 de
  multi-dispositivo, skill `ordenar`, regla "reubicar sí, borrar jamás".

## v1.0 — 2026-07-23 · Kit inicial

- Método completo, 8 skills, 6 guías, permisos de solo-lectura pre-aprobados.
