# Administración de Sistemas Operativos (UD1) — Chuleta Completa y Ejercicios Resueltos en Bash

Manual de consulta rápida para el examen práctico de Shell Scripting en GNU/Linux: preparación del entorno sin bloqueos, sintaxis esencial, trampas frecuentes, recetas listas para copiar y 14 ejercicios resueltos y comentados.

---

## 1. Preparación del Entorno en el Examen (Fase 0)

Nada más sentarte, ejecuta estos pasos en la terminal para no estropear los archivos originales de `recursos/`:

```bash
# 1. Comprobar dónde estás y qué hay en recursos/
pwd
ls -la
ls -la recursos/

# 2. Crear carpeta de entrega limpia y carpeta de pruebas temporal
mkdir -p ~/entrega_MODELO ~/zona_pruebas
cp -r recursos/ ~/zona_pruebas/recursos_copia

# 3. Crear los scripts con la cabecera obligatoria y permisos de ejecución
cd ~/entrega_MODELO
printf '#!/bin/bash\n\n' > parte.sh
cp parte.sh revision.sh
cp parte.sh documentos.sh
cp parte.sh espera.sh
chmod 700 *.sh
ls -l
```

### Reglas de oro y trampas de examen
* **Línea 1 obligatoria:** Todos los scripts deben empezar exactamente por `#!/bin/bash` (sin espacios delante).
* **Ejecución:** Lanza siempre con `./script.sh arg1 arg2` o `bash script.sh`. **Nunca uses `sh script.sh`** porque en Debian/Ubuntu carga `dash` y fallan los corchetes dobles `[[ ]]`, las expresiones regulares `=~` y los contadores `((i++))`.
* **Nunca hardcodees rutas:** Jamás escribas `recursos/archivo.txt` dentro del código; usa siempre `"$1"`, `"$2"`.
* **Comillas dobles siempre:** Rodea todas las variables de ruta con comillas (`"$origen"`, `"$fichero"`) por si contienen espacios.
* **Comparar rutas iguales:** Quita la barra final `/` antes de comparar: `[[ "${origen%/}" == "${destino%/}" ]]`.
* **Comodines vacíos (`*.txt`):** Si no hay ningún `.txt` en la carpeta, Bash deja el literal `"/ruta/*.txt"`. Pon siempre `[[ -f "$f" ]] || continue` al inicio del bucle `for`.
* **Colisiones en destino:** Usa `-e` (`[[ -e "$destino/$nombre" ]]`) si te piden comprobar si ya existe *cualquier entrada* (archivo o carpeta) con ese nombre.
* **Prohibido `cat fichero | while read`:** Crea un *subshell* y los contadores vuelven a `0` al terminar el bucle. Usa siempre `done < "$fichero"`.

---

## 2. Variables, Argumentos, Aritmética y Comparadores

### Variables y Argumentos Especiales
* Sin espacios alrededor del `=` al asignar (`nombre="Ana"`).
* Capturar salida de comandos: `fecha=$(date '+%Y-%m-%d %H:%M:%S')` y `lineas=$(wc -l < "$fich")`.
* Lectura por teclado: `read -r -p "Introduce dato: " var`.

| Variable | Significado | Ejemplo de uso |
| :--- | :--- | :--- |
| `$0` | Nombre con el que se invocó el script. | `echo "Uso: $0 <arg1> <arg2>"` |
| `$1`, `$2`, `$3` | Primer, segundo y tercer argumento. | `archivo="$1"; destino="$2"` |
| `$#` | Número total de argumentos recibidos. | `if [[ $# -ne 2 ]]; then exit 1; fi` |
| `$@` | Todos los argumentos por separado. | `for ruta in "$@"; do ... done` |
| `$?` | Código de salida del último comando (`0` = OK, `1..255` = Error). | `echo "Estado: $?"` |
| `exit 0` / `exit 1` | Finaliza el script devolviendo éxito (`0`) o código de error (`1`, `2`). | `exit 0` |

### Aritmética con Enteros `$(( ... ))`
```bash
suma=$((a + b))
resta=$((a - b))
producto=$((a * b))
division=$((a / b))      # División entera (descarta decimales)
resto=$((a % b))         # Módulo / resto de la división
((contador++))           # Incrementar contador en 1
```

### Comparadores en `[[ ... ]]`

| Categoría | Operadores disponibles | Ejemplo |
| :--- | :--- | :--- |
| **Enteros** | `-eq` (`==`), `-ne` (`!=`), `-gt` (`>`), `-ge` (`>=`), `-lt` (`<`), `-le` (`<=`) | `[[ $libre -lt $min_gb ]]` |
| **Texto** | `==`, `!=`, `-z` (vacía), `-n` (no vacía), `=~` (regex) | `[[ "$linea" == "FIN" ]]` |
| **Archivos/Carpetas** | `-e` (existe), `-f` (archivo regular), `-d` (carpeta), `-s` (>0 bytes), `-r`, `-w`, `-x` | `[[ -f "$f" && -r "$f" ]]` |
| **Lógicos** | `&&` (Y), `||` (O), `!` (NO) | `[[ ! -d "$carpeta" ]]` |

---

## 3. Recetas de Validación Listas para Copiar y Pegar

```bash
# 1. Exactamente N argumentos
if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <arg1> <arg2>"
    exit 1
fi

# 2. Texto NO vacío y NO formado solo por espacios
if [[ -z "${1// /}" ]]; then
    echo "Error: el dato no puede estar vacío ni tener solo espacios."
    exit 1
fi

# 3. Entero entre 0 y 9999 (sin signos ni ceros iniciales, salvo el 0)
if [[ ! "$2" =~ ^(0|[1-9][0-9]{0,3})$ ]]; then
    echo "Error: debe ser un entero entre 0 y 9999."
    exit 1
fi

# 4. Entero positivo mayor que 0 (1 a 9999)
if [[ ! "$2" =~ ^[1-9][0-9]{0,3}$ ]]; then
    echo "Error: debe ser un entero mayor que 0."
    exit 1
fi

# 5. Entero dentro de un rango concreto (ej. entre 1 y 10)
if [[ ! "$2" =~ ^([1-9]|10)$ ]]; then
    echo "Error: debe ser un entero entre 1 y 10."
    exit 1
fi

# 6. Limpiar salto de línea Windows (\r) y comprobar 3 campos exactos (2 ';')
linea="${linea%$'\r'}"
solo_pc="${linea//[^;]/}"
if [[ ${#solo_pc} -ne 2 ]]; then
    echo "Aviso: formato incorrecto -> $linea"
    continue
fi

# 7. Porcentaje entero evitando división entre 0
if [[ $validos -eq 0 ]]; then
    porcentaje=0
else
    porcentaje=$(( (alertas * 100) / validos ))
fi
```

---

## 4. Estructuras de Control (`if`, `case`, `while`, `for`)

### Condicional `if`
```bash
if [[ condicion_1 ]]; then
    # Bloque 1
elif [[ condicion_2 ]]; then
    # Bloque 2
else
    # Bloque por defecto
fi
```

### Selección múltiple `case` y Menú persistente `while true`
```bash
while true; do
    echo ""
    echo "1 | Consultar"
    echo "2 | Copiar"
    echo "0 | Salir"
    read -r -p "Elige una opción: " opcion

    case "$opcion" in
        1) echo "Consultando..." ;;
        2) echo "Copiando..." ;;
        0) echo "Saliendo..."; exit 0 ;;
        *) echo "Aviso: opción no válida." ;;
    esac
done
```

### Lectura de fichero línea a línea (`while` + `IFS`)
```bash
while IFS= read -r linea || [[ -n "$linea" ]]; do
    linea="${linea%$'\r'}"
    [[ -z "$linea" || "$linea" == \#* ]] && continue
    [[ "$linea" == "FIN" ]] && break

    IFS=';' read -r campo1 campo2 campo3 <<< "$linea"
    echo "$campo1 | $campo2 | $campo3"
done < "$fichero"
```

### Bucle `for` (Archivos de una carpeta y rango numérico)
```bash
# Recorrer archivos .txt de primer nivel
for fichero in "$origen"/*.txt; do
    [[ -f "$fichero" ]] || continue
    nombre=$(basename "$fichero")
    lineas=$(wc -l < "$fichero")
    echo "$nombre -> $lineas líneas"
done

# Bucle numérico de 1 a N
for ((i=1; i<=cantidad; i++)); do
    mkdir -p "$base/elemento_$i"
done
```

---

## 5. Batería Completa de 14 Ejercicios Resueltos

### Ejercicio 1 (Mock A): Parte de intervención (`parte.sh`)
* **Enunciado:** Recibe `<codigo>` y `<carpeta>`. El código no puede estar vacío ni ser solo espacios. Crea la carpeta si no existe (error si es archivo o sin permisos). Pide por teclado el responsable hasta que no esté vacío ni sean solo espacios. Añade los datos al final de `parte.txt`, aplica permisos `600` y sale con `0`.

```bash
#!/bin/bash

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

while true; do
    read -r -p "Nombre de la persona responsable: " responsable
    if [[ -n "${responsable// /}" ]]; then
        break
    fi
    echo "Aviso: el nombre no puede estar vacío ni contener solo espacios."
done

salida="$carpeta/parte.txt"
{
    echo "----------------------------------------"
    echo "Código: $codigo"
    echo "Responsable: $responsable"
    echo "Cuenta ejecutora: $USER"
    echo "Fecha y hora: $(date '+%Y-%m-%d %H:%M:%S')"
} >> "$salida"

chmod 600 "$salida"
echo "Parte guardado en: $salida"
exit 0
```

---

### Ejercicio 2 (Mock A): Revisión del inventario (`revision.sh`)
* **Enunciado:** Recibe `<inventario>` legible y `<minimo_gb>` (entero > 0). Formato `equipo;libre;ram`. Ignora vacías y `#`. Para en `FIN`. Descarta líneas con formato erróneo avisando. Alerta si `libre < minimo` o `ram < 4` (una sola alerta por equipo). Muestra totales y porcentaje entero.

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

    [[ -z "$linea" || "$linea" == \#* ]] && continue
    [[ "$linea" == "FIN" ]] && break

    solo_pc="${linea//[^;]/}"
    if [[ ${#solo_pc} -ne 2 ]]; then
        echo "Aviso: formato incorrecto (no tiene 3 campos) -> $linea"
        continue
    fi

    IFS=';' read -r equipo libre ram <<< "$linea"
    if [[ -z "$equipo" || ! "$libre" =~ ^(0|[1-9][0-9]{0,3})$ || ! "$ram" =~ ^(0|[1-9][0-9]{0,3})$ ]]; then
        echo "Aviso: datos inválidos en la entrada -> $linea"
        continue
    fi

    ((validos++))
    fallo_esp=0
    fallo_ram=0
    [[ $libre -lt $min_gb ]] && fallo_esp=1
    [[ $ram -lt 4 ]] && fallo_ram=1

    if [[ $fallo_esp -eq 1 && $fallo_ram -eq 1 ]]; then
        echo "ALERTA [$equipo]: espacio (${libre}GB < ${min_gb}GB) y memoria (${ram}GB < 4GB)."
        ((alertas++))
    elif [[ $fallo_esp -eq 1 ]]; then
        echo "ALERTA [$equipo]: espacio insuficiente (${libre}GB < ${min_gb}GB)."
        ((alertas++))
    elif [[ $fallo_ram -eq 1 ]]; then
        echo "ALERTA [$equipo]: memoria insuficiente (${ram}GB < 4GB)."
        ((alertas++))
    fi
done < "$inventario"

if [[ $validos -eq 0 ]]; then
    pct=0
else
    pct=$(( (alertas * 100) / validos ))
fi

echo "Equipos válidos: $validos | Con alerta: $alertas | Porcentaje alerta: ${pct}%"
exit 0
```

---

### Ejercicio 3 (Mock A): Panel de documentos (`documentos.sh`)
* **Enunciado:** Recibe `<origen>` (carpeta legible) y `<destino>` (carpeta escribible), distintas entre sí. Menú persistente: `1` Consultar `.txt` legibles y no vacíos del primer nivel (nombre, líneas y totales), `2` Copiarlos sin sobrescribir si ya existe cualquier entrada con ese nombre (copiados, omitidos, fallidos), `0` Salir.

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

### Ejercicio 4 (Mock A): Confirmación de tarea por señal (`espera.sh`)
* **Enunciado:** Recibe `<ruta_senal>` y `<max_comprobaciones>` (entero 1..10). Comprueba inmediatamente si existe como archivo regular (`-f`, una carpeta no vale). Si existe, muestra `Tarea completada` + intentos y sale con `0`. Si no, espera 1s entre intentos. Si agota el máximo, muestra `Tiempo agotado` + intentos y sale con `2` sin esperar tras el último intento.

```bash
#!/bin/bash

if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <ruta_senal> <max_comprobaciones_1_a_10>"
    exit 1
fi

senal="$1"
max="$2"

if [[ ! "$max" =~ ^([1-9]|10)$ ]]; then
    echo "Error: el máximo debe ser un entero entre 1 y 10."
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

### Ejercicio 5: CLI personal y configuración del PATH (`instalar_cli.sh`)
* **Enunciado:** Crea `~/misScripts` si no existe, guarda dentro un comando ejecutable llamado `micomando` y añade la ruta al `PATH` en `~/.bashrc` sin duplicarla si ya existía.

```bash
#!/bin/bash

dir_scripts="$HOME/misScripts"
mkdir -p "$dir_scripts"

cat << 'INNER' > "$dir_scripts/micomando"
#!/bin/bash
echo "Ejecución correcta de micomando por $USER"
INNER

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

### Ejercicio 6: Alta masiva de usuarios desde CSV (`alta_usuarios.sh`)
* **Enunciado:** Recibe un fichero con formato `usuario;ruta_home;shell`. Comprueba permisos de administrador (`$EUID -ne 0`), verifica que el usuario no exista ya en `/etc/passwd` y crea la cuenta con `useradd`.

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
        if useradd -m -d "$home" -s "$shell" "$usuario"; then
            echo "Creado: $usuario"
        fi
    fi
done < "$1"

exit 0
```

---

### Ejercicio 7: Auditoría de cuentas reales en `/etc/passwd` (`auditar_passwd.sh`)
* **Enunciado:** Lee `/etc/passwd` (o el fichero pasado como argumento) separado por `:`, filtra usuarios humanos (`UID >= 1000` y `UID < 65534`) y avisa si su carpeta personal no existe.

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

### Ejercicio 8: Inspector multi-ruta por argumentos variables (`inspeccionar.sh`)
* **Enunciado:** Recibe una o más rutas como argumentos (`$@`). Para cada ruta indica si es carpeta, archivo regular (detallando si está vacío o tiene contenido y si es ejecutable) o si no existe, mostrando un resumen final.

```bash
#!/bin/bash

if [[ $# -lt 1 ]]; then
    echo "Uso: $0 <ruta1> [ruta2 ...]"
    exit 1
fi

dirs=0
archivos=0
no_existen=0

for ruta in "$@"; do
    if [[ -d "$ruta" ]]; then
        echo "[CARPETA]   $ruta"
        ((dirs++))
    elif [[ -f "$ruta" ]]; then
        estado="vacío"
        [[ -s "$ruta" ]] && estado="con datos"
        ejec="no ejecutable"
        [[ -x "$ruta" ]] && ejec="ejecutable"
        echo "[ARCHIVO]   $ruta ($estado, $ejec)"
        ((archivos++))
    else
        echo "[NO EXISTE] $ruta"
        ((no_existen++))
    fi
done

echo "Resumen -> Carpetas: $dirs | Archivos: $archivos | No existen: $no_existen"
exit 0
```

---

### Ejercicio 9: Calculadora con validación de enteros y `case` (`calculadora.sh`)
* **Enunciado:** Recibe `<num1> <suma|resta|mult|div> <num2>`. Valida que ambos números sean enteros entre `0` y `9999` y evita la división entre cero.

```bash
#!/bin/bash

if [[ $# -ne 3 ]]; then
    echo "Uso: $0 <num1> <suma|resta|mult|div> <num2>"
    exit 1
fi

n1="$1"
op="$2"
n2="$3"

if [[ ! "$n1" =~ ^(0|[1-9][0-9]{0,3})$ || ! "$n2" =~ ^(0|[1-9][0-9]{0,3})$ ]]; then
    echo "Error: ambos números deben ser enteros entre 0 y 9999."
    exit 1
fi

case "$op" in
    suma)
        echo "Resultado: $((n1 + n2))"
        ;;
    resta)
        echo "Resultado: $((n1 - n2))"
        ;;
    mult)
        echo "Resultado: $((n1 * n2))"
        ;;
    div)
        if [[ $n2 -eq 0 ]]; then
            echo "Error: división entre cero."
            exit 1
        fi
        echo "Cociente: $((n1 / n2)) | Resto: $((n1 % n2))"
        ;;
    *)
        echo "Error: operación '$op' no válida."
        exit 1
        ;;
esac

exit 0
```

---

### Ejercicio 10: Estadísticas de calificaciones (`notas.sh`)
* **Enunciado:** Lee un fichero con formato `alumno;nota` (enteros de `0` a `10`). Ignora líneas vacías y comentarios `#`. Calcula registros válidos, aprobados (`>= 5`), suspensos, nota máxima, mínima y media entera.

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

    solo_pc="${linea//[^;]/}"
    [[ ${#solo_pc} -ne 1 ]] && continue

    IFS=';' read -r alumno nota <<< "$linea"
    if [[ -z "${alumno// /}" || ! "$nota" =~ ^(10|[0-9])$ ]]; then
        echo "Aviso: línea ignorada -> $linea"
        continue
    fi

    ((total++))
    suma=$((suma + nota))
    [[ $nota -ge 5 ]] && ((aprob++)) || ((susp++))
    [[ $nota -gt $max ]] && max=$nota
    [[ $nota -lt $min ]] && min=$nota
done < "$1"

if [[ $total -eq 0 ]]; then
    echo "No hay registros válidos."
    exit 0
fi

echo "Registros: $total | Aprobados: $aprob | Suspensos: $susp"
echo "Máxima: $max | Mínima: $min | Media entera: $((suma / total))"
exit 0
```

---

### Ejercicio 11: Clasificador de archivos por extensión (`clasificar.sh`)
* **Enunciado:** Recibe `<carpeta_origen>` y `<carpeta_destino>`. Recorre los archivos regulares del primer nivel del origen y los copia en subcarpetas `textos/`, `scripts/`, `logs/` y `otros/` dentro del destino según su extensión.

```bash
#!/bin/bash

if [[ $# -ne 2 || ! -d "$1" || ! -r "$1" || ! -x "$1" ]]; then
    echo "Uso: $0 <carpeta_origen> <carpeta_destino>"
    exit 1
fi

origen="$1"
destino="$2"

mkdir -p "$destino/textos" "$destino/scripts" "$destino/logs" "$destino/otros" || exit 1
copiados=0

for f in "$origen"/*; do
    [[ -f "$f" ]] || continue
    nombre=$(basename "$f")

    case "$nombre" in
        *.txt) sub="textos" ;;
        *.sh)  sub="scripts" ;;
        *.log) sub="logs" ;;
        *)     sub="otros" ;;
    esac

    if cp "$f" "$destino/$sub/$nombre" 2>/dev/null; then
        ((copiados++))
    fi
done

echo "Archivos clasificados correctamente: $copiados"
exit 0
```

---

### Ejercicio 12: Limpieza interactiva con registro (`limpiar.sh`)
* **Enunciado:** Recibe `<carpeta>`. Busca archivos regulares vacíos (`0` bytes) o terminados en `.tmp`, pregunta confirmación `s/n` por teclado y anota cada archivo borrado en `borrados.log` dentro de esa carpeta.

```bash
#!/bin/bash

if [[ $# -ne 1 || ! -d "$1" || ! -w "$1" || ! -x "$1" ]]; then
    echo "Uso: $0 <carpeta_con_permiso_escritura>"
    exit 1
fi

carpeta="$1"
borrados=0

for f in "$carpeta"/*; do
    [[ -f "$f" ]] || continue
    nombre=$(basename "$f")
    [[ "$nombre" == "borrados.log" ]] && continue

    if [[ ! -s "$f" || "$nombre" == *.tmp ]]; then
        read -r -p "¿Eliminar '$nombre'? (s/n): " resp
        if [[ "$resp" == "s" || "$resp" == "S" ]]; then
            if rm "$f" 2>/dev/null; then
                echo "$(date '+%Y-%m-%d %H:%M:%S') - Eliminado: $nombre" >> "$carpeta/borrados.log"
                ((borrados++))
            fi
        fi
    fi
done

echo "Total eliminados: $borrados"
exit 0
```

---

### Ejercicio 13: Generador de lote de carpetas (`generar_lote.sh`)
* **Enunciado:** Recibe `<carpeta_base>`, `<prefijo>` (no vacío ni solo espacios) y `<cantidad>` (entero `1..50`). Crea `N` carpetas numeradas con un archivo `ficha.txt` en modo `640` dentro de cada una.

```bash
#!/bin/bash

if [[ $# -ne 3 ]]; then
    echo "Uso: $0 <carpeta_base> <prefijo> <cantidad_1_a_50>"
    exit 1
fi

base="$1"
prefijo="$2"
cantidad="$3"

if [[ ! -d "$base" || ! -w "$base" || ! -x "$base" ]]; then
    echo "Error: carpeta base no válida."
    exit 1
fi

if [[ -z "${prefijo// /}" || ! "$cantidad" =~ ^[1-9][0-9]{0,3}$ || $cantidad -lt 1 || $cantidad -gt 50 ]]; then
    echo "Error: prefijo vacío o cantidad fuera de rango (1-50)."
    exit 1
fi

for ((i=1; i<=cantidad; i++)); do
    ruta="$base/${prefijo}_${i}"
    mkdir -p "$ruta"
    echo "Ficha $i creada el $(date '+%Y-%m-%d')" > "$ruta/ficha.txt"
    chmod 640 "$ruta/ficha.txt"
done

echo "Generadas $cantidad carpetas en '$base'."
exit 0
```

---

### Ejercicio 14: Monitor de espacio en disco (`monitor_disco.sh`)
* **Enunciado:** Recibe `<ruta>` y `<umbral>` (entero `1..99`). Extrae el porcentaje de ocupación de disco de esa ruta con `df -P` y devuelve estado `2` si iguala o supera el umbral, o `0` si está por debajo.

```bash
#!/bin/bash

if [[ $# -ne 2 ]]; then
    echo "Uso: $0 <ruta> <umbral_1_a_99>"
    exit 1
fi

ruta="$1"
umbral="$2"

if [[ ! -e "$ruta" || ! "$umbral" =~ ^[1-9][0-9]{0,3}$ || $umbral -lt 1 || $umbral -gt 99 ]]; then
    echo "Error: ruta inexistente o umbral fuera de rango (1-99)."
    exit 1
fi

uso=$(df -P "$ruta" | tail -n 1 | tr -s ' ' | cut -d ' ' -f 5 | tr -d '%')

if [[ $uso -ge $umbral ]]; then
    echo "ALERTA: Uso en '$ruta' al ${uso}% (umbral ${umbral}%)."
    exit 2
fi

echo "OK: Uso en '$ruta' al ${uso}% (por debajo del umbral ${umbral}%)."
exit 0
```

---

## 6. Plantilla para redactar `pruebas.txt`

```text
MODELO: Modelo A    Código: GENERAL-A
Nombre y apellidos: Jose Aljarilla

=== PRUEBAS parte.sh ===
1. Caso correcto:
   Comando: ./parte.sh "INC-01" "../zona_pruebas/carpeta_parte" (responsable: "Carlos")
   Esperado: Crea la carpeta, guarda los datos en parte.txt con permisos 600 y devuelve exit 0.
   Resultado: Correcto. Verificado con ls -l y cat (exit 0).

2. Caso incorrecto (código solo espacios):
   Comando: ./parte.sh "   " "../zona_pruebas/carpeta_parte"
   Esperado: Muestra mensaje de error y termina con exit 1.
   Resultado: Correcto (echo $? devolvió 1).

=== PRUEBAS revision.sh ===
1. Caso correcto:
   Comando: ./revision.sh ../recursos/inventario_b8cb.txt 24
   Esperado: Ignora comentarios, detiene lectura en FIN, muestra alertas y porcentaje entero (exit 0).
   Resultado: Correcto.

2. Caso incorrecto (mínimo 0):
   Comando: ./revision.sh ../recursos/inventario_b8cb.txt 0
   Esperado: Explica el uso esperado y devuelve exit 1.
   Resultado: Correcto (exit 1).
```