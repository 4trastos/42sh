## 📖 Descripción

**42sh** es un shell completo desarrollado desde cero como parte del currículo de 42. Este proyecto implica la creación de un intérprete de comandos funcional que implementa un amplio conjunto de funcionalidades estándar de UNIX y POSIX.

El objetivo es construir un shell estable y robusto, comenzando con un núcleo mínimo y ampliándolo con características opcionales hasta obtener un shell totalmente funcional.

---

## 🚀 Características

### ✨ Parte Obligatoria

**Requisitos básicos del shell:**
- [x] Display de prompt
- [x] Ejecución de comandos con parámetros y monitorización de PATH
- [x] Manejo correcto de espacios y tabulaciones

**Requisitos específicos de 42sh:**
- [x] Edición completa de línea de comandos
- [x] Operadores de redirección:
  - `>` y `>>`
  - `<` y `<<`
  - `>&` y `<&`
- [x] Pipe `|`
- [x] Separador `;`
- [x] Operadores lógicos `&&` y `||`

**Built-ins incluidos:**
- `cd` - Cambiar directorio
- `echo` - Mostrar texto
- `exit` - Salir del shell
- `type` - Mostrar tipo de comando

### 🎯 Parte Modular (6+ características)

- [ ] Inhibidores: `"` (doble comilla), `'` (comilla simple) y `\`
- [ ] Pattern matching (globbing): `*`, `?`, `[]`, `!` e intervalos
- [ ] Expansión de tilde `~` y formatos adicionales de parámetros
- [ ] Grupos de control y sub-shells: `()`, `{}`
- [ ] Sustitución de comandos: `$()`
- [ ] Expansión aritmética: `$(( ))`
- [ ] Sustitución de procesos: `<()` y `>()`
- [ ] Gestión completa del historial
- [ ] Autocompletado contextual dinámico
- [ ] Modos de edición Vi y Readline
- [ ] Gestión de alias (`alias` y `unalias`)
- [ ] Tabla hash y built-in `hash`
- [ ] Built-in `test` con operadores POSIX

### 🎁 Bonus

- [ ] Scripting de shell (while, for, if, case, function)
- [ ] Autocompletado para parámetros de comandos/built-ins
- [ ] Shell totalmente compatible con POSIX

---

## 🛠️ Compilación

```bash
git clone <tu-repositorio>
cd 42sh
make
```

El ejecutable se llamará `42sh`.

### Reglas del Makefile:
- `make` - Compila el proyecto
- `make clean` - Limpia archivos objeto
- `make fclean` - Limpia todo (incluyendo ejecutable)
- `make re` - Recompila desde cero

---

## 📋 Requisitos del Sistema

- **Bibliotecas permitidas:**
  - Libc completa
  - Readline (`-lreadline`)
  - Termcap y/o ncurses (`-ltermcap` y/o `-lncurses`)

- **Compilador:** C/C++ (estándar de 42)

---

## ⚙️ Uso

Ejecuta el shell:
```bash
./42sh
```

Una vez dentro, puedes usar comandos como en cualquier shell UNIX:

```bash
$ ls -la
$ echo "Hola mundo" > archivo.txt
$ cat archivo.txt | grep "Hola"
$ cd /ruta/directorio && ls
$ export MI_VARIABLE=valor
$ set
$ unset MI_VARIABLE
```

---

## 🧪 Pruebas

El proyecto incluye pruebas automatizadas para verificar la estabilidad y correcto funcionamiento. Para ejecutarlas:

```bash
make test
```

---

## ⚠️ Notas Importantes

- **Estabilidad > Características:** Un shell estable con funcionalidades básicas vale más que uno lleno de características que fallan.
- **Sin fugas de memoria:** El programa no debe tener memory leaks.
- **Manejo de señales:** Todas las señales deben ser manejadas correctamente.
- **Comportamiento POSIX:** En caso de duda sobre un comportamiento, referirse al estándar POSIX.

---

## 📁 Estructura del Proyecto

```
42sh/
├── Makefile
├── libft/          # Biblioteca propia
│   └── Makefile
├── srcs/           # Código fuente
├── includes/       # Archivos de cabecera
├── tests/          # Pruebas automatizadas
└── README.md
```

---

## 👥 Autores

- [4trastos](https://github.com/4trastos) - info@4trastos.com

---

## 📝 Licencia

Este proyecto es parte del currículo de 42 y se comparte con fines educativos.


