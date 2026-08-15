# Entorno de IA local para programar — Aider + Ollama en Windows 11 (v2, corregida)

Guía verificada el 2026-08-15 contra la documentación y el código fuente de
Aider y Ollama. Sustituye a la versión anterior, que tenía errores que impedían
completar la instalación en una máquina limpia (detalle al final, sección
"Qué se corrigió").

**Máquina objetivo:** Windows 11 x64 **24H2 o superior** (en las ediciones
Home/Pro, 22H2 y 23H2 ya no reciben soporte de Microsoft), Intel Core i7-1255U (sin tarjeta gráfica
dedicada), 40 GB de RAM, SSD ~1 TB.

---

## 0. Qué esperar antes de empezar (léelo, evita decepciones)

- **Todo corre en el procesador (CPU).** Esta máquina no tiene tarjeta gráfica
  utilizable para IA: la gráfica integrada Intel Iris Xe existe, pero Ollama no
  la aprovecha (su soporte para gráficas integradas es experimental y en una
  iGPU no aporta velocidad — puede incluso rendir peor que la CPU).
- **La espera larga no es generar la respuesta, es "leer" tu proyecto.**
  Aider le manda al modelo un resumen del proyecto completo antes de cada
  petición. En CPU, digerir esa entrada (el *prefill*) puede tardar minutos la
  primera vez. Es normal; no está colgado.
- **Más RAM no da más velocidad.** La RAM es el tamaño de la estantería; la
  velocidad la pone el ancho de banda de memoria del procesador, que aquí es
  fijo. Un modelo denso más grande sería *más lento*, no mejor. Por eso esta
  guía usa un modelo **MoE** (mezcla de expertos): guarda mucho conocimiento en
  RAM (~19 GB) pero solo activa una fracción pequeña por cada palabra que
  genera — calidad de modelo grande a velocidad de modelo chico. Es la única
  forma de aprovechar los 40 GB de esta máquina.
- **Cualquier modelo por internet (API) será mejor que cualquiera local en
  esta máquina.** Local te da privacidad total y costo cero; la nube te da
  calidad y velocidad muy superiores a cambio de que tu código salga de tu
  computadora. La sección 8 explica cómo combinar ambos.

**Requisito de consola:** todo se ejecuta en una consola de PowerShell
**NORMAL, sin Administrador**. Cuando un instalador necesite permisos, Windows
mostrará la ventana de confirmación (UAC) y le das "Sí". Así todo queda
instalado para tu usuario, no para la cuenta de administrador.

---

## 1. Validación previa del sistema

```powershell
$ErrorActionPreference = 'Stop'

# Espacio en disco: los dos modelos ocupan ~25 GB
$libresGB = [math]::Round((Get-PSDrive -Name C).Free / 1GB, 1)
"Espacio libre en C: $libresGB GB"
if ($libresGB -lt 30) { throw "Se necesitan al menos 30 GB libres en C:" }
# (Si vas a guardar los modelos en OTRA unidad con OLLAMA_MODELS — ver paso 4 —
#  aplica este chequeo a esa unidad en vez de C:)

# Conectividad con el servidor real de descargas de modelos (HTTPS, no ping)
$conexion = Test-NetConnection -ComputerName 'registry.ollama.ai' -Port 443 -WarningAction SilentlyContinue
if (-not $conexion.TcpTestSucceeded) {
    throw "Sin conexión HTTPS con registry.ollama.ai. Revisa internet/firewall antes de seguir."
}
"Validación previa: OK"
```

> Por qué así: la versión anterior hacía ping a `ollama.com` (los modelos no se
> descargan de ahí, y muchos servidores no responden ping) y además ignoraba el
> resultado. Y usaba `exit`, que pegado en una consola la **cierra entera**;
> `throw` detiene el bloque sin matar la ventana.

---

## 2. Instalación de herramientas base (winget)

```powershell
# Los flags van en un ARRAY: PowerShell los pasa como argumentos separados.
# (En un string único, winget los recibe pegados como un solo argumento y falla.)
$flags = @('--silent', '--accept-source-agreements', '--accept-package-agreements')

winget install --id Git.Git $flags
winget install --id Python.Python.3.12 $flags     # Aider soporta Python 3.10–3.14
winget install --id Ollama.Ollama $flags
# Opcional (editor; no es necesario para Aider):
winget install --id Microsoft.VisualStudioCode $flags

# Recargar el PATH en esta misma sesión. OJO: el instalador de Python vía
# winget NO se agrega solo al PATH (limitación conocida del paquete), así que
# su carpeta se añade aquí a mano, junto con la de pipx (%USERPROFILE%\.local\bin):
$rutaPython = "$env:LOCALAPPDATA\Programs\Python\Python312"
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' +
            [Environment]::GetEnvironmentVariable('Path','User') + ';' +
            "$rutaPython;$rutaPython\Scripts;" +
            "$env:USERPROFILE\.local\bin"

# Verificar que 'python' existe y no es el acceso directo de la Microsoft
# Store (un señuelo de Windows 11 que abre la tienda en vez de Python):
$py = (Get-Command python -ErrorAction SilentlyContinue).Source
if (-not $py) {
    throw "No se encontró python. Comprueba que exista la carpeta $rutaPython (si instalaste otra versión, ajusta la ruta de arriba) y repite este bloque."
}
if ($py -like '*WindowsApps*') {
    throw "El comando 'python' apunta al señuelo de la Store. Desactívalo en: Configuración > Aplicaciones > Configuración avanzada de aplicaciones > Alias de ejecución de aplicaciones (apaga los dos de 'python'), y repite SOLO este bloque en esta misma consola."
}
"Herramientas base: OK ($py)"
```

---

## 3. Aider aislado con pipx + identidad de Git

```powershell
python -m pip install --user --upgrade pip pipx
python -m pipx ensurepath

# --force hace que re-ejecutar este paso no falle si ya estaba instalado
python -m pipx install aider-chat --force

# Git necesita saber quién firma los cambios; sin esto, TODO commit falla
# en una máquina nueva. EDITA las dos líneas con tus datos reales:
if (-not (git config --global user.name))  { git config --global user.name  "Tu Nombre" }
if (-not (git config --global user.email)) { git config --global user.email "tu@correo.com" }
# Freno de seguridad: si pegaste el bloque sin editarlo, esto te detiene aquí
# (evita que todos tus commits queden firmados con una identidad falsa):
if ((git config --global user.name) -eq 'Tu Nombre') {
    git config --global --unset user.name
    git config --global --unset user.email
    throw "Edita el bloque con tu nombre y correo reales y vuelve a ejecutarlo."
}

# Verificación de binarios (si alguno falla aquí, no sigas)
git --version
python --version
ollama --version
aider --version
```

> Nota: si `aider --version` no se reconoce, cierra y reabre la consola (el
> PATH de pipx a veces solo aplica en sesiones nuevas) y repite solo esa línea.

---

## 4. Motor Ollama y descarga de modelos

```powershell
# Comprobar si el servidor de Ollama ya responde en su puerto (no basta con
# que exista el proceso: proceso vivo no significa puerto escuchando)
function Test-Ollama {
    try { (Invoke-RestMethod -Uri 'http://127.0.0.1:11434' -TimeoutSec 2) -match 'Ollama' }
    catch { $false }
}

if (-not (Test-Ollama)) {
    Start-Process -FilePath 'ollama' -ArgumentList 'serve' -WindowStyle Hidden
    $intentos = 0
    while (-not (Test-Ollama) -and $intentos -lt 30) { Start-Sleep -Seconds 2; $intentos++ }
    if (-not (Test-Ollama)) { throw "Ollama no respondió tras 60 segundos. Abre la app 'Ollama' desde el menú Inicio y reintenta." }
}
"Ollama: activo"

# Modelo PRINCIPAL — qwen3-coder:30b (MoE: ~19 GB en RAM, solo ~3.3B parámetros
# activos por token => en CPU rinde como un modelo chico con calidad de uno grande)
ollama pull qwen3-coder:30b

# Modelo LIGERO de respaldo, para pruebas rápidas
ollama pull qwen2.5-coder:7b

# Prueba de humo del motor
ollama run qwen3-coder:30b "Responde únicamente: OK"
```

> Si prefieres que los modelos no vivan en C:, define antes la variable
> `OLLAMA_MODELS` apuntando a otra carpeta y reinicia Ollama.

---

## 5. Configuración de Aider (mínima a propósito)

```powershell
# ATENCIÓN a la codificación: el archivo debe escribirse SIN BOM (una marca
# invisible que Out-File -Encoding utf8 agrega en PowerShell 5.1 y que hace
# que Aider muera al arrancar con "unrecognized arguments"). Por eso se usa
# .NET directamente:
$config = "model: ollama_chat/qwen3-coder:30b`n"
[System.IO.File]::WriteAllText(
    "$env:USERPROFILE\.aider.conf.yml",
    $config,
    [System.Text.UTF8Encoding]::new($false)   # $false = sin BOM
)
"Config de Aider escrita: $env:USERPROFILE\.aider.conf.yml"
```

Por qué solo una línea:

- **`edit-format` no se toca.** Para modelos que no conoce, Aider aplica solo
  el formato `whole` (el más tolerante con modelos locales). Fijar `diff` a
  mano, como hacía la versión anterior, *desactivaba* esa protección.
- **Ventana de contexto: no hace falta configurarla.** El Aider actual la
  calcula solo en cada petición (tamaño del mensaje + margen de respuesta).
- **`OLLAMA_API_BASE` tampoco**: en local, Aider ya usa `localhost:11434` por
  defecto.
- `auto-commits` y `map-tokens` de la versión anterior eran los valores de
  fábrica: decoración.

### Atajo `code-ai` en PowerShell (opcional)

```powershell
if (-not (Test-Path $PROFILE)) { New-Item -Type File -Path $PROFILE -Force | Out-Null }

# La marca evita duplicar el bloque si re-ejecutas la guía
$marca = '# === code-ai (aider) ==='
if (-not (Select-String -Path $PROFILE -Pattern $marca -SimpleMatch -Quiet)) {
    Add-Content -Path $PROFILE -Value @'

# === code-ai (aider) ===
function code-ai { aider @args }
'@
}
"Atajo listo. Estará disponible al abrir una consola NUEVA."
```

---

## 6. Extensiones de VS Code (opcional)

Solo si instalaste VS Code en el paso 2:

```powershell
code --install-extension usernamehw.errorlens
code --install-extension eamodio.gitlens
code --install-extension ms-python.python
```

> La versión anterior instalaba también `Continue` y declaraba "integración IDE
> activa", pero nunca la configuraba para hablar con Ollama: quedaba muerta.
> Si la quieres, instálala y sigue su asistente de configuración señalando tu
> Ollama local; hasta entonces, mejor no fingir que está integrada.

---

## 7. Prueba integrada de punta a punta (POC)

```powershell
# En la carpeta del usuario, NO en C:\ raíz (un repo creado como Administrador
# queda con dueño equivocado y Git lo rechaza después por "dubious ownership")
$prueba = "$env:USERPROFILE\AI-Test"
New-Item -ItemType Directory -Path $prueba -Force | Out-Null
Set-Location $prueba
git init

[System.IO.File]::WriteAllText(
    "$prueba\main.py",
    "def calcular_impuesto(monto):`n    # TODO: calcular el 19% de IVA`n    pass`n",
    [System.Text.UTF8Encoding]::new($false)
)

git add main.py
git commit -m "Inicio de prueba"

# Invocación no interactiva. PACIENCIA: la primera ejecución carga el modelo
# en RAM y procesa el prompt; pueden ser varios minutos sin salida visible.
aider --message "Implementa calcular_impuesto: aplica 19% de IVA y retorna el total con impuesto incluido." --yes-always main.py

# Comprobar el resultado
Get-Content "$prueba\main.py"
git log -n 1 --oneline
```

La prueba pasa si `main.py` tiene la función implementada y el último commit
es de Aider. Si algo falló, el mensaje de error de la consola dice en qué paso.

---

## 8. Opción híbrida: modelos por internet (cuando la calidad importa más que la privacidad)

Aider funciona igual con modelos en la nube — y en esta máquina serán
**mucho** mejores y más rápidos que cualquier modelo local. El intercambio es
claro: tu código viaja a los servidores del proveedor.

- **Google Gemini** tiene nivel gratuito con límites diarios. Ojo: en el plan
  gratuito Google puede usar lo que envías para entrenar sus modelos — no
  mandes código confidencial por esa vía. Los nombres de modelo cambian cada
  pocos meses (la serie 1.5 que citaba la guía anterior ya no existe); consulta
  la lista vigente en https://aider.chat/docs/llms.html y luego:

  ```powershell
  $env:GEMINI_API_KEY = "tu_clave"     # se crea gratis en https://aistudio.google.com
  aider --model gemini/<modelo-vigente>
  ```

- Regla práctica: **local para código privado o trabajo sin internet; nube
  para el trabajo serio donde la calidad manda.** Cambiar es un solo flag
  `--model`; tu configuración local queda intacta.

---

## Qué se corrigió respecto a la guía anterior (resumen de la auditoría)

1. **Winget nunca era silencioso**: los flags iban en un string único que
   winget recibía como un solo argumento inválido. → Array.
2. **El config de Aider lo mataba al arrancar**: `Out-File -Encoding utf8`
   (PowerShell 5.1) escribía un BOM que Aider no digiere. → Escritura sin BOM.
3. **La prueba moría antes de empezar**: sin `user.name`/`user.email` de Git,
   el primer commit falla en toda máquina nueva. → Se configuran en el paso 3.
4. **`edit-format: diff` desactivaba la protección** que Aider trae para
   modelos locales débiles. → Se deja el default seguro (`whole`).
5. **Administrador para todo**: innecesario y contraproducente (perfil y
   permisos equivocados). → Consola normal + UAC puntual.
6. **Esperas ciegas y chequeos falsos**: `Start-Sleep 3` como única espera del
   servidor, "verificar puerto" que solo miraba el proceso, y un manual final
   que declaraba "todo activo" sin comprobar nada. → Bucle de readiness real y
   sin reportes de éxito prefabricados.
7. **Modelo principal**: 7B denso → `qwen3-coder:30b` MoE (~19 GB, más rápido
   por token activo y muy superior en código; los 40 GB de RAM por fin sirven).
8. **Referencias muertas**: Windows 22H2 y Gemini 1.5 Pro ya no existen como
   opciones soportadas. → 24H2+ y modelos vigentes.
