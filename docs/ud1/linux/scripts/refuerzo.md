# Actividades Scripts_refuerzo — Manual Completo y Guía Táctica de Examen (ASO UD1)

---

# PARTE I: TEORÍA COMPLETA DE SHELL SCRIPTING EN LINUX (BASH)

## 1. ¿Qué es un Script y cómo se crea?

Un script de shell es un archivo de texto plano que contiene una lista de comandos de Linux. En lugar de escribir diez comandos uno a uno en la terminal cada día, los guardas dentro de un archivo (normalmente terminado en `.sh`) y Linux los ejecuta en orden de arriba abajo.

### Paso 1: El Shebang (Línea 1 obligatoria)
En Linux existen varios intérpretes de comandos (`sh`, `bash`, `zsh`). Para decirle al sistema que debe leer nuestro archivo usando Bash, la **primera línea del archivo** debe ser exactamente `#!/bin/bash` (sin espacios antes). Las líneas que empiezan por `#` (a partir de la línea 2) son comentarios que Linux ignora y sirven para explicar el código.

```bash
#!/bin/bash
# Este es mi primer script en Bash
echo "Hola, el sistema está funcionando correctamente"
```

### Paso 2: Dar permisos de ejecución y lanzar el script
Cuando creas un archivo de texto nuevo en Linux, solo tiene permisos de lectura y escritura, pero no de ejecución. Para poder lanzarlo necesitas darle permiso de ejecución (`+x` o código octal `700` / `755`) y escribir `./` delante de su nombre (que significa «busca el archivo en la carpeta actual»):

```bash
chmod 700 primer_script.sh
./primer_script.sh
```

> **Regla vital:** Ejecuta siempre tus scripts con `./script.sh` o `bash script.sh`. **Nunca** uses `sh script.sh`, porque en sistemas Debian/Ubuntu `sh` apunta a un intérprete básico (`Dash`) donde fallan los corchetes dobles `[[ ]]`, las expresiones regulares `=~` y los contadores `((i++))`.

---

## 2. Variables y Lectura de Datos

Una variable es una caja con nombre donde guardas un dato (un texto, un número o una ruta) para usarlo más adelante en el script.

* **Regla de oro 1 (al crear):** Nunca pongas espacios alrededor del signo `=`. Si escribes `nombre = "Ana"`, Bash dará error porque creerá que `nombre` es un comando.
* **Regla de oro 2 (al leer):** Para sacar el valor de la caja, pon un símbolo del dólar `$` delante del nombre y rodéalo siempre de comillas dobles `"$variable"` para evitar fallos si contiene espacios.

```bash
# 1. Asignar valores fijos
nombre="Carlos"
carpeta="/home/alumno/mis documentos"
echo "Usuario: $nombre | Carpeta: $carpeta"

# 2. Guardar el resultado de un comando dentro de una variable usando $(...)
usuario_actual=$(whoami)
fecha_hoy=$(date "+%Y-%m-%d %H:%M:%S")
total_lineas=$(wc -l < "/etc/passwd")

# 3. Pedir un dato por teclado al usuario mientras se ejecuta el script
read -r -p "Escribe tu nombre completo: " alumno
echo "Bienvenido, $alumno"
```

* La opción `-p` en `read` muestra el mensaje en la misma línea antes de esperar la respuesta.
* La opción `-r` evita que Bash interprete barras invertidas (`\`) como caracteres de escape especiales.

---

## 3. Argumentos y Variables Especiales

Además de pedir datos con `read`, un script puede recibir datos directamente en el momento en que lo llamas desde la terminal (por ejemplo: `./copia.sh origen.txt destino.txt`). A esos datos se les llama **argumentos** o **parámetros posicionales**.

| Variable | Qué contiene | Ejemplo de uso |
| :--- | :--- | :--- |
| `$0` | El nombre con el que se ha llamado al propio script. | `echo "Uso: $0 <archivo>"` |
| `$1`, `$2`, `$3` ... | El primer argumento, el segundo, el tercero, etc. (Si hay más de 9, se usa `${10}`). | `archivo="$1"`<br>`destino="$2"` |
| `$#` | El número total de argumentos que el usuario ha pasado. | `if [[ $# -ne 2 ]]; then exit 1; fi` |
| `$@` | La lista completa de todos los argumentos por separado. | `for item in "$@"; do ... done` |
| `$?` | El código de salida del último comando ejecutado (`0` = todo bien; `1..255` = hubo algún error). | `mkdir "$dir"`<br>`if [[ $? -ne 0 ]]; then exit 1; fi` |

### Códigos de finalización (`exit`)
Todo programa en Linux debe avisar al sistema operativo de cómo ha terminado mediante el comando `exit`:
* `exit 0`: El script ha terminado con éxito.
* `exit 1` (o `exit 2`): El script ha terminado con error (por ejemplo, argumentos incorrectos, archivo no encontrado o tiempo agotado).

---

## 4. Aritmética (Operaciones Matemáticas)

Por defecto, Bash trata todo como texto. Si escribes `suma=2+3`, guardará el texto literal `"2+3"`. Para realizar operaciones matemáticas con **números enteros** se utiliza la expresión aritmética `$(( ... ))`:

```bash
a=14
b=4

suma=$((a + b))        # 18
resta=$((a - b))       # 10
producto=$((a * b))    # 56
division=$((a / b))    # 3 (Bash solo trabaja con enteros: descarta los decimales)
resto=$((a % b))       # 2 (el resto de dividir 14 entre 4)

# Contadores rápidos (sumar 1 o restar 1)
contador=0
((contador++))         # Ahora contador vale 1
((contador--))         # Ahora contador vuelve a valer 0
```

---

## 5. Comparadores y Condicionales (`if`)

La estructura `if` permite que el script tome decisiones según se cumpla o no una condición. En Bash moderno se recomienda usar siempre **doble corchete** `[[ ... ]]` porque es mucho más seguro con variables vacías y rutas con espacios.

```bash
if [[ condicion_1 ]]; then
    # Se ejecuta si condicion_1 es verdadera
elif [[ condicion_2 ]]; then
    # Se ejecuta si condicion_1 fue falsa, pero condicion_2 es verdadera
else
    # Se ejecuta si ninguna de las anteriores se cumplió
fi
```

### Tabla de comparadores para `[[ ... ]]`

| Categoría | Operadores disponibles | Ejemplo |
| :--- | :--- | :--- |
| **Números enteros** | `-eq` (igual), `-ne` (distinto), `-gt` (mayor que), `-ge` (mayor o igual), `-lt` (menor que), `-le` (menor o igual) | `[[ $edad -ge 18 ]]`<br>`[[ $# -ne 2 ]]` |
| **Cadenas de texto** | `==` (igual), `!=` (distinto), `-z` (está vacía), `-n` (no está vacía), `=~` (cumple patrón regular) | `[[ "$palabra" == "FIN" ]]`<br>`[[ -z "$nombre" ]]` |
| **Archivos y directorios** | `-e` (existe), `-f` (es archivo normal), `-d` (es carpeta), `-s` (existe y tiene tamaño > 0), `-r` (legible), `-w` (escribible), `-x` (ejecutable) | `[[ -f "$fich" && -r "$fich" ]]`<br>`[[ ! -d "$carpeta" ]]` |

### Operadores Lógicos (Combinar condiciones)
* `&&` (**Y lógico / AND**): La condición global solo es cierta si se cumplen ambas partes. Ejemplo: `[[ -f "$archivo" && -s "$archivo" ]]` (es archivo regular y además no está vacío).
* `||` (**O lógico / OR**): La condición global es cierta si se cumple al menos una de las partes. Ejemplo: `[[ $libre -lt 20 || $ram -lt 4 ]]`.
* `!` (**Negación / NOT**): Invierte el resultado. Ejemplo: `[[ ! -e "$ruta" ]]` (si la ruta NO existe).

---

## 6. Estructura `case` (Selección Múltiple)

Cuando quieres comparar una misma variable contra muchos posibles valores (por ejemplo, las opciones de un menú o las extensiones de un archivo), `case` es mucho más limpio y legible que encadenar muchos `elif`. Cada rama termina con doble punto y coma `;;` y el bloque entero se cierra con `esac` (`case` al revés).

```bash
read -r -p "Elige una opción (1, 2 o 0): " opcion
case "$opcion" in
    1)
        echo "Has elegido consultar los datos."
        ;;
    2)
        echo "Has elegido realizar una copia."
        ;;
    0)
        echo "Saliendo del programa."
        exit 0
        ;;
    *)
        echo "Error: opción no reconocida."
        ;;
esac
```

El comodín `*)` actúa como el `else`: captura cualquier valor que no haya coincidido con los casos anteriores (incluido pulsar Enter sin escribir nada).

---

## 7. Bucles (`while` y `for`) y Control de Flujo

Los bucles sirven para repetir un bloque de instrucciones varias veces sin tener que escribirlo repetido.

### Bucle `while` (Mientras se cumpla la condición)
Se utiliza principalmente para tres tareas en Bash:
1. Repetir una pregunta hasta que el usuario escriba un dato válido (o mantener un menú abierto con `while true`).
2. Esperar un número máximo de intentos usando un contador.
3. Leer un archivo de texto línea a línea redirigiendo el fichero al final del bucle (`done < "$fichero"`).

```bash
# Ejemplo: Leer un archivo donde cada línea tiene formato nombre;edad
while IFS=';' read -r nombre edad || [[ -n "$nombre" ]]; do
    echo "Persona: $nombre | Edad: $edad años"
done < "datos.txt"
```

La variable especial `IFS` (*Internal Field Separator*) indica qué carácter separa las columnas (en este caso el punto y coma `;`).

### Bucle `for` (Para cada elemento de una lista o rango)
Se usa cuando sabes de antemano sobre qué conjunto de elementos vas a trabajar: todos los archivos de una carpeta, todos los argumentos pasados al script o un rango numérico.

```bash
# 1. Recorrer todos los archivos .txt de una carpeta
for fichero in "$carpeta"/*.txt; do
    [[ -f "$fichero" ]] || continue
    echo "Encontrado: $(basename "$fichero")"
done

# 2. Bucle numérico clásico desde 1 hasta 5
for ((i=1; i<=5; i++)); do
    echo "Iteración número $i"
done
```

### Control dentro de los bucles: `continue` y `break`
* `continue`: Aborta la vuelta actual del bucle y salta directamente a la siguiente iteración (por ejemplo, para ignorar líneas vacías o comentarios que empiezan por `#`).
* `break`: Rompe el bucle por completo y sale de él inmediatamente (por ejemplo, al leer una línea que dice `FIN` o cuando el usuario mete un dato válido).

---

## 8. Redirecciones y Comandos Esenciales en Scripts

| Comando / Símbolo | Para qué sirve dentro de un script |
| :--- | :--- |
| `comando > archivo.txt` | Guarda la salida en `archivo.txt`. Si ya existía, **borra y sobrescribe** su contenido. |
| `comando >> archivo.txt` | **Añade** la salida al final de `archivo.txt` conservando todo lo que hubiera antes. |
| `comando 2>/dev/null` | Oculta los mensajes de error técnicos del sistema por pantalla para mostrar solo tus propios mensajes claros. |
| `basename "$ruta"` | Extrae solo el nombre del archivo eliminando las carpetas (de `/home/user/nota.txt` devuelve `nota.txt`). |
| `wc -l < "$archivo"` | Devuelve únicamente el número de líneas que tiene el archivo. |
| `sleep 1` | Detiene la ejecución del script durante 1 segundo. |
| `grep -q "patron" fich` | Busca un patrón en silencio (`-q`); devuelve código `0` si lo encuentra y `1` si no. |
| `df -P "$ruta"` | Muestra el uso de disco en formato POSIX estable (una sola línea por sistema de archivos). |

---

# PARTE II: GUÍA TÁCTICA DE EXAMEN PRÁCTICO EN BASH

## 1. Fase 0: Preparar el Entorno de Trabajo en 3 Minutos (Sin Estancarse)

En los exámenes de ASO lo primero que te bloquea es no saber dónde estás, cómo vienen los archivos de `recursos/` o cómo montar la carpeta de entrega sin estropear los datos del profesor. Sigue estos 4 pasos nada más sentarte:

### Paso 1: Ubicarte e inspeccionar los recursos del examen
Abre la terminal y comprueba en qué directorio estás y qué contienen los recursos que te han dado:

```bash
pwd                  # Confirma que estás en tu carpeta personal (/home/tu_usuario)
ls -la               # Mira qué carpetas hay (ej. recursos/)
ls -la recursos/     # Mira los archivos de prueba y sus permisos
```

### Paso 2: Crear tu carpeta de entrega y una carpeta de pruebas sucia
Nunca hagas pruebas directamente sobre `recursos/` porque si borras o modificas un archivo sin querer, perderás los datos originales de prueba. Crea dos carpetas separadas: una limpia para la entrega final y otra para hacer todas tus pruebas.

```bash
mkdir -p ~/entrega_MODELO          # Sustituye MODELO por el código que pida tu hoja (ej. entrega_GENERAL-A)
mkdir -p ~/zona_pruebas            # Carpeta temporal para ensayar sin miedo
cp -r recursos/ ~/zona_pruebas/recursos_copia
```

### Paso 3: Crear la plantilla base de los scripts y darles permisos ya
Crea todos los archivos `.sh` que pida el enunciado dentro de la carpeta de entrega con su cabecera y dales permisos de ejecución desde el principio para no olvidarlo:

```bash
cd ~/entrega_MODELO
printf '#!/bin/bash\n\n' > parte.sh
cp parte.sh revision.sh
cp parte.sh documentos.sh
cp parte.sh espera.sh
chmod 700 *.sh
ls -l                              # Verifica que todos tienen -rwx------
```

### Paso 4: Cómo editar y probar en dos terminales (Flujo rápido)
Abre dos ventanas o pestañas de terminal (o tu editor gráfico como Mousepad/Geany/VS Code + una terminal):
* **En el editor:** Escribes y guardas el script (`Ctrl + S`).
* **En la terminal:** Ejecutas el script pasando rutas y compruebas el código de salida con `echo $?`:

```bash
./revision.sh ~/recursos/inventario_b8cb.txt 24
echo "Estado de salida: $?"
```

> **Regla de oro de las rutas:** Nunca escribas dentro de tu código `recursos/archivo.txt`. Tu script debe usar siempre `"$1"`, `"$2"`... Así, cuando el profesor lo pruebe desde otra carpeta con sus propios archivos de corrección, funcionará a la primera.

---

## 2. Estructura Universal de Cualquier Script de Examen

El 95% de los ejercicios de examen siguen exactamente este esqueleto de 4 bloques. Si tienes dudas al empezar un ejercicio, escribe primero estos 4 comentarios y ve rellenando cada bloque:

```bash
#!/bin/bash

# --- BLOQUE 1: VALIDACIÓN DE ARGUMENTOS INICIALES ($# y $1, $2...) ---
if [[ $# -ne 2 ]]; then
    echo "Error: Uso correcto: $0 <arg1> <arg2>"
    exit 1
fi

# --- BLOQUE 2: VALIDACIÓN DE TIPOS, RANGOS Y PERMISOS ---
# Comprobar si $1 es archivo legible, carpeta escribible, entero en rango, etc.

# --- BLOQUE 3: LÓGICA PRINCIPAL (Bucle while, for, case, contadores) ---
# Procesar líneas, recorrer archivos, pedir datos por teclado o esperar señal.

# --- BLOQUE 4: RESUMEN FINAL, PERMISOS DE SALIDA Y EXIT 0 ---
echo "Proceso completado correctamente."
exit 0
```

---

## 3. Biblioteca Modular de Bloques («Copia y Pega por Necesidad»)

### Bloque A: Validaciones de argumentos y datos de entrada

```bash
# 1. Exactamente N argumentos (ej. 2 argumentos)
if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <dato1> <dato2>"
    exit 1
fi

# 2. Texto que NO esté vacío ni formado solo por espacios
if [[ -z "${1// /}" ]]; then
    echo "Error: el dato no puede estar vacío ni tener solo espacios."
    exit 1
fi

# 3. Entero entre 0 y 9999 (sin signos ni ceros a la izquierda salvo 0)
if [[ ! "$2" =~ ^(0|[1-9][0-9]{0,3})$ ]]; then
    echo "Error: debe ser un entero entre 0 y 9999."
    exit 1
fi

# 4. Entero positivo mayor que 0 (1 a 9999)
if [[ ! "$2" =~ ^[1-9][0-9]{0,3}$ ]]; then
    echo "Error: debe ser un entero mayor que cero."
    exit 1
fi

# 5. Entero dentro de un rango concreto (ej. entre 1 y 10)
if [[ ! "$2" =~ ^([1-9]|10)$ ]]; then
    echo "Error: el número debe estar entre 1 y 10."
    exit 1
fi
```

### Bloque B: Validaciones de archivos y carpetas

```bash
# 1. Archivo regular existente y con permiso de lectura
if [[ ! -f "$archivo" || ! -r "$archivo" ]]; then
    echo "Error: '$archivo' no es un archivo legible."
    exit 1
fi

# 2. Carpeta existente con permisos para listar y entrar (origen)
if [[ ! -d "$origen" || ! -r "$origen" || ! -x "$origen" ]]; then
    echo "Error: '$origen' no es una carpeta accesible para lectura."
    exit 1
fi

# 3. Carpeta existente con permisos para crear archivos dentro (destino)
if [[ ! -d "$destino" || ! -w "$destino" || ! -x "$destino" ]]; then
    echo "Error: '$destino' no permite guardar archivos."
    exit 1
fi

# 4. Crear carpeta si no existe; si existe pero es archivo o sin permisos, dar error
if [[ -e "$carpeta" ]]; then
    if [[ ! -d "$carpeta" || ! -w "$carpeta" || ! -x "$carpeta" ]]; then
        echo "Error: '$carpeta' no es una carpeta válida."
        exit 1
    fi
else
    mkdir "$carpeta" 2>/dev/null || { echo "Error al crear '$carpeta'."; exit 1; }
fi
```

### Bloque C: Lectura por teclado, porcentajes, sobrescritura y trampas

```bash
# 1. Pedir dato por teclado hasta que no esté vacío ni sean solo espacios
while true; do
    read -r -p "Introduce el dato: " dato
    [[ -n "${dato// /}" ]] && break
    echo "Aviso: el dato no puede estar vacío."
done

# 2. Calcular porcentaje entero evitando división entre 0
if [[ $total -eq 0 ]]; then
    porcentaje=0
else
    porcentaje=$(( (parcial * 100) / total ))
fi

# 3. Copiar archivo solo si NO existe nada con ese nombre en el destino (-e)
if [[ -e "$destino/$nombre" ]]; then
    ((omitidos++))
else
    cp "$origen/$nombre" "$destino/$nombre" 2>/dev/null && ((copiados++)) || ((fallidos++))
fi

# 4. Limpiar salto de línea Windows (\r) y comprobar 3 campos exactos (2 ';')
linea="${linea%$'\r'}"
solo_pc="${linea//[^;]/}"
if [[ ${#solo_pc} -ne 2 ]]; then
    echo "Aviso: formato incorrecto -> $linea"
    continue
fi
```

### Trampas de examen que debes vigilar siempre
* **Comparar carpetas distintas sin que afecte la barra final `/`:** Usa `[[ "${origen%/}" == "${destino%/}" ]]`.
* **Comodines vacíos (`*.txt`):** Si una carpeta no tiene ningún `.txt`, Bash deja el texto literal `"/ruta/*.txt"`. Protege el bucle con `[[ -f "$f" ]] || continue`.
* **Prohibido `cat archivo | while read`:** Crea un *subshell* y los contadores vuelven a `0` al salir del bucle. Redirige siempre con `done < "$archivo"`.

---

# PARTE III: BATERÍA COMPLETA DE 14 EJERCICIOS RESUELTOS Y EXPLICADOS

## Ejercicio 1 (Simulacro Mock 1): Parte de intervención (`parte.sh`)
* **Qué pide:** Recibe `<codigo_intervencion>` y `<carpeta_trabajo>`. Código sin solo espacios. Crea la carpeta si no existe (error si es archivo o sin permisos). Pide responsable por teclado hasta que sea válido. Añade los datos al final de `parte.txt` con `>>` (identificando cada dato), deja permisos `600` y sale con `0`.

```bash
#!/bin/bash

# 1. Validar número de argumentos y que el código no sea solo espacios
if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <codigo_intervencion> <carpeta_trabajo>"
    exit 1
fi

codigo="$1"
carpeta="$2"

if [[ -z "${codigo// /}" ]]; then
    echo "Error: el código no puede estar vacío ni tener solo espacios."
    exit 1
fi

# 2. Comprobar carpeta existente o crearla
if [[ -e "$carpeta" ]]; then
    if [[ ! -d "$carpeta" || ! -w "$carpeta" || ! -x "$carpeta" ]]; then
        echo "Error: '$carpeta' existe pero no es una carpeta escribible."
        exit 1
    fi
else
    if ! mkdir "$carpeta" 2>/dev/null; then
        echo "Error: no se pudo crear la carpeta '$carpeta'."
        exit 1
    fi
fi

# 3. Pedir responsable en bucle hasta que tenga al menos un carácter distinto de espacio
while true; do
    read -r -p "Nombre de la persona responsable: " responsable
    if [[ -n "${responsable// /}" ]]; then
        break
    fi
    echo "Aviso: el nombre no puede estar vacío ni contener solo espacios."
done

# 4. Guardar al final de parte.txt conservando registros previos
salida="$carpeta/parte.txt"
{
    echo "----------------------------------------"
    echo "Código: $codigo"
    echo "Responsable: $responsable"
    echo "Cuenta ejecutora: $USER"
    echo "Fecha y hora: $(date '+%Y-%m-%d %H:%M:%S')"
} >> "$salida"

# 5. Permisos rw------- (600) solo para el propietario
chmod 600 "$salida"
echo "Parte guardado en: $salida"
exit 0
```

---

## Ejercicio 2 (Simulacro Mock 2): Revisión de inventario (`revision.sh`)
* **Qué pide:** Recibe `<ruta_inventario>` legible y `<minimo_espacio_GB>` (entero > 0). Formato `equipo;libre;ram`. Ignora líneas vacías y `#`. Para al encontrar exactamente `FIN`. Descarta líneas con mal formato avisando. Alerta si `libre < minimo` o `ram < 4` (una sola alerta por equipo aunque fallen ambos). Muestra equipos válidos, con alerta y porcentaje entero. Termina con estado `0`.

```bash
#!/bin/bash

if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <ruta_inventario> <minimo_espacio_GB>"
    exit 1
fi

inventario="$1"
min_gb="$2"

if [[ ! -f "$inventario" || ! -r "$inventario" ]]; then
    echo "Error: '$inventario' no es un archivo legible. Uso: $0 <ruta_inventario> <minimo_espacio_GB>"
    exit 1
fi

if [[ ! "$min_gb" =~ ^[1-9][0-9]{0,3}$ ]]; then
    echo "Error: el mínimo debe ser un entero mayor que 0. Uso: $0 <ruta_inventario> <minimo_espacio_GB>"
    exit 1
fi

validos=0
alertas=0

while IFS= read -r linea || [[ -n "$linea" ]]; do
    linea="${linea%$'\r'}"

    # 1. Ignorar vacías y comentarios (#)
    [[ -z "$linea" || "$linea" == \#* ]] && continue

    # 2. Detener lectura exactamente en FIN
    [[ "$linea" == "FIN" ]] && break

    # 3. Validar exactamente 3 campos (2 separadores ';')
    solo_pc="${linea//[^;]/}"
    if [[ ${#solo_pc} -ne 2 ]]; then
        echo "Aviso: entrada descartada (no tiene 3 campos) -> $linea"
        continue
    fi

    IFS=';' read -r equipo libre ram <<< "$linea"
    if [[ -z "$equipo" || ! "$libre" =~ ^(0|[1-9][0-9]{0,3})$ || ! "$ram" =~ ^(0|[1-9][0-9]{0,3})$ ]]; then
        echo "Aviso: entrada descartada (datos inválidos) -> $linea"
        continue
    fi

    ((validos++))

    # 4. Evaluar alertas (una sola alerta por equipo)
    fallo_esp=0
    fallo_ram=0
    [[ $libre -lt $min_gb ]] && fallo_esp=1
    [[ $ram -lt 4 ]] && fallo_ram=1

    if [[ $fallo_esp -eq 1 && $fallo_ram -eq 1 ]]; then
        echo "ALERTA [$equipo]: espacio libre (${libre}GB < ${min_gb}GB) y memoria (${ram}GB < 4GB)."
        ((alertas++))
    elif [[ $fallo_esp -eq 1 ]]; then
        echo "ALERTA [$equipo]: espacio libre insuficiente (${libre}GB < ${min_gb}GB)."
        ((alertas++))
    elif [[ $fallo_ram -eq 1 ]]; then
        echo "ALERTA [$equipo]: memoria insuficiente (${ram}GB < 4GB)."
        ((alertas++))
    fi
done < "$inventario"

if [[ $validos -eq 0 ]]; then
    porcentaje=0
else
    porcentaje=$(( (alertas * 100) / validos ))
fi

echo "----------------------------------------"
echo "Equipos válidos revisados: $validos"
echo "Equipos con alerta:        $alertas"
echo "Porcentaje con alerta:     ${porcentaje}%"
exit 0
```

---

## Ejercicio 3 (Simulacro Mock 3): Panel de documentos (`documentos.sh`)
* **Qué pide:** Recibe `<carpeta_origen>` y `<carpeta_destino>` (existentes, distintas, origen legible y destino escribible). Menú persistente: `1` Consultar `.txt` legibles y no vacíos del primer nivel (nombre, líneas y totales), `2` Copiarlos sin sobrescribir si ya existe cualquier entrada con ese nombre (copiados, omitidos, fallidos), `0` Salir con mensaje de despedida y estado `0`.

```bash
#!/bin/bash

if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <carpeta_origen> <carpeta_destino>"
    exit 1
fi

origen="$1"
destino="$2"

if [[ ! -d "$origen" || ! -r "$origen" || ! -x "$origen" ]]; then
    echo "Error: la carpeta origen no existe o no permite lectura."
    exit 1
fi

if [[ ! -d "$destino" || ! -w "$destino" || ! -x "$destino" ]]; then
    echo "Error: la carpeta destino no existe o no permite escritura."
    exit 1
fi

if [[ "${origen%/}" == "${destino%/}" ]]; then
    echo "Error: origen y destino deben ser carpetas distintas."
    exit 1
fi

while true; do
    echo ""
    echo "1 | Consultar documentos"
    echo "2 | Guardar una copia"
    echo "0 | Terminar"
    read -r -p "Selecciona una opción: " opcion

    case "$opcion" in
        1)
            mostrados=0
            suma_lineas=0
            for f in "$origen"/*.txt; do
                if [[ -f "$f" && -r "$f" && -s "$f" ]]; then
                    nombre=$(basename "$f")
                    lineas=$(wc -l < "$f")
                    echo " - $nombre: $lineas líneas"
                    ((mostrados++))
                    suma_lineas=$((suma_lineas + lineas))
                fi
            done
            if [[ $mostrados -eq 0 ]]; then
                echo "No hay documentos .txt legibles con contenido en el origen."
            else
                echo "Documentos mostrados: $mostrados | Total de líneas: $suma_lineas"
            fi
            ;;
        2)
            copiados=0
            omitidos=0
            fallidos=0
            for f in "$origen"/*.txt; do
                if [[ -f "$f" && -r "$f" && -s "$f" ]]; then
                    nombre=$(basename "$f")
                    if [[ -e "$destino/$nombre" ]]; then
                        ((omitidos++))
                    else
                        if cp "$f" "$destino/$nombre" 2>/dev/null; then
                            ((copiados++))
                        else
                            ((fallidos++))
                        fi
                    fi
                fi
            done
            echo "Copiados: $copiados | Omitidos: $omitidos | Fallidos: $fallidos"
            ;;
        0)
            echo "Programa finalizado."
            exit 0
            ;;
        *)
            echo "Aviso: opción no válida."
            ;;
    esac
done
```

---

## Ejercicio 4 (Simulacro Mock 4): Confirmación de tarea por señal (`espera.sh`)
* **Qué pide:** Recibe `<ruta_senal>` y `<max_comprobaciones>` (entero `1..10`). Comprueba inmediatamente si existe como archivo regular (`-f`, una carpeta no vale). Si existe, muestra `Tarea completada` + intentos y sale con `0`. Si no, espera 1s entre intentos. Si agota el máximo, muestra `Tiempo agotado` + intentos y sale con `2` sin dormir tras el último intento.

```bash
#!/bin/bash

if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <ruta_senal> <max_comprobaciones_1_a_10>"
    exit 1
fi

senal="$1"
max="$2"

if [[ ! "$max" =~ ^([1-9]|10)$ ]]; then
    echo "Error: el máximo de comprobaciones debe ser un entero entre 1 y 10."
    exit 1
fi

intentos=0

while [[ $intentos -lt $max ]]; do
    ((intentos++))

    if [[ -f "$senal" ]]; then
        echo "Tarea completada (comprobaciones realizadas: $intentos)."
        exit 0
    fi

    if [[ $intentos -lt $max ]]; then
        sleep 1
    fi
done

echo "Tiempo agotado (comprobaciones realizadas: $intentos)."
exit 2
```

---

## Ejercicio 5: CLI personal y configuración del PATH (`instalar_cli.sh`)
* **Patrón del temario:** Crea `~/misScripts` si no existe, guarda un comando propio ejecutable dentro y añade la carpeta al `PATH` en `~/.bashrc` sin duplicarla si ya estaba.

```bash
#!/bin/bash

dir_scripts="$HOME/misScripts"
mkdir -p "$dir_scripts"

cat << 'EOF' > "$dir_scripts/micomando"
#!/bin/bash
echo "Ejecución correcta de micomando por el usuario $USER"
EOF

chmod u+x "$dir_scripts/micomando"

if grep -q 'misScripts' "$HOME/.bashrc" 2>/dev/null; then
    echo "La ruta ya estaba configurada en ~/.bashrc."
else
    echo 'export PATH="$HOME/misScripts:$PATH"' >> "$HOME/.bashrc"
    echo "Ruta añadida a ~/.bashrc. Ejecuta: source ~/.bashrc"
fi

exit 0
```

---

## Ejercicio 6: Creación masiva de usuarios desde archivo CSV (`alta_usuarios.sh`)
* **Patrón del temario:** Lee un fichero con líneas `usuario;ruta_home;shell`, comprueba permisos de root (`$EUID -ne 0`), verifica que el usuario no exista ya en `/etc/passwd` y crea la cuenta con `useradd -m -d "$home" -s "$shell" "$usuario"`.

```bash
#!/bin/bash

if [[ $# -ne 1 || ! -f "$1" || ! -r "$1" ]]; then
    echo "Uso: $0 <fichero_usuarios_csv>"
    exit 1
fi

if [[ $EUID -ne 0 ]]; then
    echo "Error: este script requiere permisos de administración (sudo)."
    exit 1
fi

while IFS= read -r linea || [[ -n "$linea" ]]; do
    linea="${linea%$'\r'}"
    [[ -z "$linea" || "$linea" == \#* ]] && continue

    IFS=';' read -r usuario home shell <<< "$linea"
    if [[ -z "$usuario" || -z "$home" || -z "$shell" ]]; then
        echo "Aviso: línea incompleta -> $linea"
        continue
    fi

    if grep -q "^${usuario}:" /etc/passwd; then
        echo "Omitido: el usuario '$usuario' ya existe."
    else
        useradd -m -d "$home" -s "$shell" "$usuario" && echo "Creado: $usuario"
    fi
done < "$1"

exit 0
```

---

## Ejercicio 7: Auditoría de usuarios reales en `/etc/passwd` (`auditar_passwd.sh`)
* **Patrón del temario:** Recorre `/etc/passwd` separado por `:`, filtra cuentas humanas (`UID >= 1000` y `UID < 65534`), comprueba si su carpeta personal existe y muestra su shell.

```bash
#!/bin/bash

fichero="${1:-/etc/passwd}"

if [[ ! -f "$fichero" || ! -r "$fichero" ]]; then
    echo "Error: no se puede leer '$fichero'."
    exit 1
fi

total=0
sin_home=0

while IFS=':' read -r usuario pass uid gid info home shell; do
    [[ ! "$uid" =~ ^[0-9]+$ ]] && continue

    if [[ $uid -ge 1000 && $uid -lt 65534 ]]; then
        ((total++))
        if [[ ! -d "$home" ]]; then
            echo "ALERTA: $usuario (UID $uid) no tiene carpeta home ($home)"
            ((sin_home++))
        else
            echo "OK: $usuario (UID $uid) | Home: $home | Shell: $shell"
        fi
    fi
done < "$fichero"

echo "Total cuentas revisadas: $total | Sin directorio personal: $sin_home"
exit 0
```

---

## Ejercicio 8: Inspector multi-ruta por argumentos variables (`inspeccionar.sh`)
* **Patrón del temario:** Recorre todos los argumentos recibidos con `for ruta in "$@"` (admitiendo 1 o muchos) y clasifica cada ruta según su tipo y permisos.

```bash
#!/bin/bash

if [[ $# -lt 1 ]]; then
    echo "Uso: $0 <ruta1> [ruta2 ...]"
    exit 1
fi

for ruta in "$@"; do
    if [[ -d "$ruta" ]]; then
        echo "[CARPETA]   $ruta"
    elif [[ -f "$ruta" ]]; then
        tam="vacío"
        [[ -s "$ruta" ]] && tam="con datos"
        exe="no ejecutable"
        [[ -x "$ruta" ]] && exe="ejecutable"
        echo "[ARCHIVO]   $ruta ($tam, $exe)"
    else
        echo "[NO EXISTE] $ruta"
    fi
done

exit 0
```

---

## Ejercicio 9: Calculadora con validación de enteros y `case` (`calculadora.sh`)
* **Patrón del temario:** Valida 3 argumentos (`num1 operador num2`), controla divisiones entre cero y opera con `$((...))`.

```bash
#!/bin/bash

if [[ $# -ne 3 ]]; then
    echo "Uso: $0 <num1> <suma|resta|mult|div> <num2>"
    exit 1
fi

if [[ ! "$1" =~ ^(0|[1-9][0-9]{0,3})$ || ! "$3" =~ ^(0|[1-9][0-9]{0,3})$ ]]; then
    echo "Error: ambos números deben ser enteros entre 0 y 9999."
    exit 1
fi

case "$2" in
    suma)
        echo "Resultado: $(( $1 + $3 ))"
        ;;
    resta)
        echo "Resultado: $(( $1 - $3 ))"
        ;;
    mult)
        echo "Resultado: $(( $1 * $3 ))"
        ;;
    div)
        [[ $3 -eq 0 ]] && { echo "Error: división entre cero."; exit 1; }
        echo "Cociente: $(( $1 / $3 )) | Resto: $(( $1 % $3 ))"
        ;;
    *)
        echo "Error: operación no válida."
        exit 1
        ;;
esac

exit 0
```

---

## Ejercicio 10: Estadísticas de calificaciones: máximo, mínimo y media (`notas.sh`)
* **Patrón del temario:** Lee líneas `alumno;nota` (`0..10`), calcula aprobados, suspensos, nota máxima, mínima y media entera.

```bash
#!/bin/bash

if [[ $# -ne 1 || ! -f "$1" || ! -r "$1" ]]; then
    echo "Uso: $0 <fichero_notas>"
    exit 1
fi

total=0
aprob=0
susp=0
suma=0
max=-1
min=11

while IFS= read -r linea || [[ -n "$linea" ]]; do
    linea="${linea%$'\r'}"
    [[ -z "$linea" || "$linea" == \#* ]] && continue

    IFS=';' read -r alumno nota <<< "$linea"
    if [[ -z "${alumno// /}" || ! "$nota" =~ ^(10|[0-9])$ ]]; then
        continue
    fi

    ((total++))
    suma=$((suma + nota))
    [[ $nota -ge 5 ]] && ((aprob++)) || ((susp++))
    [[ $nota -gt $max ]] && max=$nota
    [[ $nota -lt $min ]] && min=$nota
done < "$1"

[[ $total -eq 0 ]] && { echo "Sin registros válidos."; exit 0; }

echo "Registros: $total | Aprobados: $aprob | Suspensos: $susp"
echo "Máxima: $max | Mínima: $min | Media entera: $((suma / total))"
exit 0
```

---

## Ejercicio 11: Clasificador de archivos por extensión (`clasificar.sh`)
* **Patrón del temario:** Recorre una carpeta origen (sin subcarpetas) y copia cada archivo regular a subcarpetas `textos/`, `scripts/`, `logs/` y `otros/` en el destino usando `case`.

```bash
#!/bin/bash

if [[ $# -ne 2 || ! -d "$1" || ! -r "$1" || ! -x "$1" ]]; then
    echo "Uso: $0 <carpeta_origen> <carpeta_destino>"
    exit 1
fi

mkdir -p "$2/textos" "$2/scripts" "$2/logs" "$2/otros" || exit 1
copiados=0

for f in "$1"/*; do
    [[ -f "$f" ]] || continue
    nombre=$(basename "$f")
    case "$nombre" in
        *.txt) sub="textos" ;;
        *.sh)  sub="scripts" ;;
        *.log) sub="logs" ;;
        *)     sub="otros" ;;
    esac
    cp "$f" "$2/$sub/$nombre" 2>/dev/null && ((copiados++))
done

echo "Archivos clasificados: $copiados"
exit 0
```

---

## Ejercicio 12: Limpieza interactiva de archivos vacíos y temporales (`limpiar.sh`)
* **Patrón del temario:** Busca archivos de 0 bytes (`! -s`) o `*.tmp`, pide confirmación `s/n` por teclado y anota cada borrado en un log con fecha.

```bash
#!/bin/bash

if [[ $# -ne 1 || ! -d "$1" || ! -w "$1" || ! -x "$1" ]]; then
    echo "Uso: $0 <carpeta_con_permiso_escritura>"
    exit 1
fi

borrados=0

for f in "$1"/*; do
    [[ -f "$f" ]] || continue
    nombre=$(basename "$f")
    [[ "$nombre" == "borrados.log" ]] && continue

    if [[ ! -s "$f" || "$nombre" == *.tmp ]]; then
        read -r -p "¿Eliminar '$nombre'? (s/n): " resp
        if [[ "$resp" == "s" || "$resp" == "S" ]]; then
            if rm "$f" 2>/dev/null; then
                echo "$(date '+%Y-%m-%d %H:%M:%S') - Eliminado: $nombre" >> "$1/borrados.log"
                ((borrados++))
            fi
        fi
    fi
done

echo "Total eliminados: $borrados"
exit 0
```

---

## Ejercicio 13: Generador de carpetas y archivos numerados (`generar_lote.sh`)
* **Patrón del temario:** Bucle `for ((i=1; i<=n; i++))` para crear `N` subcarpetas con un archivo inicial dentro de cada una.

```bash
#!/bin/bash

if [[ $# -ne 3 || ! -d "$1" || ! -w "$1" || -z "${2// /}" || ! "$3" =~ ^[1-9][0-9]{0,3}$ || $3 -gt 50 ]]; then
    echo "Uso: $0 <carpeta_base> <prefijo> <cantidad_1_a_50>"
    exit 1
fi

for ((i=1; i<=$3; i++)); do
    ruta="$1/${2}_${i}"
    mkdir -p "$ruta"
    echo "Ficha $i creada el $(date '+%Y-%m-%d')" > "$ruta/ficha.txt"
    chmod 640 "$ruta/ficha.txt"
done

echo "Generadas $3 carpetas en '$1'."
exit 0
```

---

## Ejercicio 14: Monitor de espacio en disco con alerta por umbral (`monitor_disco.sh`)
* **Patrón del temario:** Extrae el porcentaje de uso de disco de una ruta con `df -P` y devuelve `exit 2` si iguala o supera el umbral.

```bash
#!/bin/bash

if [[ $# -ne 2 || ! -e "$1" || ! "$2" =~ ^[1-9][0-9]{0,3}$ || $2 -lt 1 || $2 -gt 99 ]]; then
    echo "Uso: $0 <ruta> <umbral_1_a_99>"
    exit 1
fi

uso=$(df -P "$1" | tail -n 1 | tr -s ' ' | cut -d ' ' -f 5 | tr -d '%')

if [[ $uso -ge $2 ]]; then
    echo "ALERTA: Uso en '$1' al ${uso}% (umbral ${2}%)."
    exit 2
else
    echo "OK: Uso en '$1' al ${uso}%."
    exit 0
fi
```

---

# PARTE IV: PLANTILLA DE `pruebas.txt` Y CHECKLIST FINAL DE ENTREGA

## 1. Plantilla de `pruebas.txt`

Reserva los últimos 10 minutos para rellenar `pruebas.txt` dentro de tu carpeta de entrega (`entrega_MODELO`) y comprobar que no falta nada:

```text
MODELO: Modelo A    Código: GENERAL-A
Nombre y apellidos: Jose Aljarilla

=== PRUEBAS parte.sh ===
1. Caso correcto:
   Comando: ./parte.sh "INC-101" "../zona_pruebas/carpeta_parte" (responsable: "Laura")
   Esperado: Crea la carpeta, guarda los datos en parte.txt con permisos 600 y devuelve exit 0.
   Resultado: Correcto. Verificado con ls -l y cat (exit 0).

2. Caso incorrecto (código solo espacios):
   Comando: ./parte.sh "   " "../zona_pruebas/carpeta_parte"
   Esperado: Muestra mensaje de error y termina con exit 1.
   Resultado: Correcto (echo $? devolvió 1).

=== PRUEBAS revision.sh ===
1. Caso correcto:
   Comando: ./revision.sh ~/recursos/inventario_b8cb.txt 24
   Esperado: Ignora comentarios, detiene lectura en FIN, muestra alertas y porcentaje entero (exit 0).
   Resultado: Correcto.

2. Caso incorrecto (mínimo 0):
   Comando: ./revision.sh ~/recursos/inventario_b8cb.txt 0
   Esperado: Explica el uso esperado y devuelve exit 1.
   Resultado: Correcto (exit 1).

=== PRUEBAS documentos.sh ===
1. Caso correcto (consulta y copia):
   Comando: ./documentos.sh ~/recursos/documentos ~/zona_pruebas/copias
   Esperado: Opción 1 muestra .txt con contenido y totales; Opción 2 copia sin sobrescribir.
   Resultado: Correcto.

2. Segunda copia sobre el mismo destino:
   Comando: ./documentos.sh ~/recursos/documentos ~/zona_pruebas/copias (Opción 2 repetida)
   Esperado: Omite los archivos que ya existen en destino y conserva los originales sin cambios.
   Resultado: Correcto (Copiados: 0 | Omitidos: X | Fallidos: 0).

3. Caso incorrecto (carpetas iguales):
   Comando: ./documentos.sh ~/recursos/documentos ~/recursos/documentos
   Esperado: Explica el problema y termina con exit 1.
   Resultado: Correcto (exit 1).

=== PRUEBAS espera.sh ===
1. Caso correcto (señal existente):
   Comando: ./espera.sh ~/recursos/terminado_b8cb.flag 5
   Esperado: Muestra "Tarea completada (comprobaciones realizadas: 1)." y sale con exit 0.
   Resultado: Correcto (exit 0).

2. Caso de tiempo agotado (señal inexistente):
   Comando: ./espera.sh ../zona_pruebas/no_existe.flag 3
   Esperado: Realiza 3 comprobaciones esperando 1s entre ellas, muestra "Tiempo agotado" y sale con exit 2.
   Resultado: Correcto (exit 2).

3. Caso incorrecto (máximo fuera de rango):
   Comando: ./espera.sh ~/recursos/terminado_b8cb.flag 15
   Esperado: Explica el problema y termina con exit 1.
   Resultado: Correcto (exit 1).
```

## 2. Checklist antes de levantar la mano

1. ¿Están todos los `.sh` y `pruebas.txt` dentro de la carpeta exacta que pide el enunciado (ej. `entrega_GENERAL-A`)?
2. ¿Empiezan todos los scripts en la línea 1 con `#!/bin/bash`?
3. ¿Tienen todos permisos de ejecución (`chmod 700 *.sh`)?
4. ¿Están todas las variables de rutas entre comillas dobles (`"$1"`, `"$origen"`)?
5. ¿Has comprobado con `echo $?` que devuelven `0` cuando todo va bien y `1` o `2` en los errores?
