# Guía 9 — Su taller y sus terminales

## La idea en una frase

**Una máquina potente hace el trabajo; las demás solo la miran y le hablan.**

Su laptop grande (la que tiene el procesador fuerte y el disco de 1 TB) es el
**taller**: ahí viven los archivos, ahí corre el asistente, ahí se procesan los
documentos pesados. Su laptop liviana, la tablet y el todo-en-uno son
**terminales**: desde cualquiera de ellas abre la misma sesión del taller y
sigue trabajando donde la dejó — sin copiar nada, sin que los archivos salgan de
la máquina grande.

Esto se llama **Control remoto** en Claude. Es lo que Rafael usa entre sus dos
laptops, y funciona así:

1. En el taller, abra la sesión de Claude y dígale `/remote-control` (o active
   "Control remoto" en el menú de la sesión). Deje la máquina encendida y sin
   suspender (Configuración de Windows → Energía → "Nunca" suspender cuando
   está enchufada).
2. En cualquier terminal, entre a la app de Claude o a claude.ai/code con su
   cuenta. Verá la sesión del taller y podrá escribirle como si estuviera
   sentado frente a ella.
3. Lo que usted escribe desde la tablet lo ejecuta la laptop grande, sobre sus
   archivos, y usted ve el resultado en la tablet.

## Qué vive en cada lugar

| Lugar | Qué va ahí | Quién lo toca |
|---|---|---|
| **Disco del taller** | Borradores, versiones, iteraciones, archivos de trabajo, las "reglas de la casa" del asistente | Solo el asistente, desde el taller |
| **Su Google Drive (Despacho)** | Versiones **finales**: tableros, cierres, lo que va a compartir o leer desde el teléfono | Se copia desde el taller cuando usted aprueba |
| **OneDrive de la empresa** | Documentos de consulta (expedientes, libros, lo que la administración mantiene) | **Solo lectura** desde el asistente |
| **Los terminales** | Nada. Solo la app de Claude | Usted, para hablarle |

Regla de oro: **un archivo maestro vive en un solo sitio**. Si el mismo Excel
existe en dos máquinas o en dos nubes, tarde o temprano una versión pisa a la
otra (es lo que pasa con las carpetas compartidas de OneDrive cuando dos
personas las editan). El asistente trabaja sobre el original del taller y deja
copias fechadas en Drive; nunca al revés.

## El único momento en que debe estar frente al taller

Cuando un programa nuevo pide **autorización en el navegador** (la pantalla de
Google o Microsoft que dice "Permitir"). Esa ventana se abre en la máquina
grande y hay que darle clic ahí. Pasa una vez por servicio, no cada día. Si le
ocurre estando lejos, un programa de escritorio remoto (Chrome Remote Desktop,
o la "Asistencia rápida" que trae Windows) le permite dar ese clic desde el
terminal.

Las conexiones de claude.ai (Gmail, Calendario, Drive) **no** tienen ese
problema: se autorizan desde la web en cualquier aparato, una sola vez, y
valen para todos.

## Qué se instala en cada terminal

En la laptop liviana conviene tener el mismo paquete (las mismas órdenes y
reglas) aunque no tenga los archivos: así, si un día el taller está apagado,
puede resolver lo urgente desde ahí. La frase de la guía 08 lo deja igual:

> **"Sincroniza mi oficina con mi repositorio personal de GitHub."**

En la tablet y el teléfono no se instala nada: la app de Claude basta.

## Tres reglas de seguridad que valen más que cualquier programa

1. **Ninguna contraseña en ningún chat.** Ni la del banco, ni la del correo,
   ni "para que la crees tú". Las contraseñas se escriben en la ventana del
   servicio, nunca en la conversación. Lo que se pega en un chat queda
   guardado en el historial.
2. **Nada de la empresa en chats gratuitos o personales.** Ni un extracto, ni
   una nómina, ni un correo de un cliente "para que me lo resuma rápido". Lo
   personal (consejos, el carro, la casa) puede ir a cualquier asistente
   gratuito; lo de la empresa solo al asistente de la empresa, con cuenta de
   pago o bajo contrato, que no usa sus datos para entrenar.
3. **Una cuenta por persona, nunca compartida.** Compartir una licencia entre
   varias personas mezcla los correos de todos, agota la cuota y viola las
   condiciones del servicio. Si el equipo crece, se contrata por persona o por
   consumo; Rafael sabe cómo.

## Cuando el equipo crezca

Si más personas van a usar un asistente para su correo y sus pendientes, hay
dos caminos razonables, y Rafael puede montar cualquiera:

- **Un asiento por persona** (la app de Claude con su propia cuenta): lo más
  simple, cada quien con su correo y sus datos aislados.
- **Por consumo** (una cuenta de empresa que paga solo lo que se usa): mucho
  más barato para usos ligeros — un triage de correo diario cuesta centavos —
  pero requiere que alguien técnico lo monte y lo mantenga.

Lo que **no** se recomienda: cuentas compartidas, ni mover los datos de la
empresa a asistentes gratuitos, ni instalar servidores propios "para ahorrar":
salen más caros que el consumo real y necesitan mantenimiento permanente.
