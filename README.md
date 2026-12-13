# Sistema Escolar - Actividad 06: Arreglos y búsqueda

Sexta actividad del curso de POO en C++. Se agregan operaciones de búsqueda,
eliminación y modificación sobre los arreglos de alumnos.

## 🎯 Temas

- Arreglos de tipo `string`.
- Búsqueda lineal (secuencial).
- Eliminación física con desplazamiento de elementos.

## 📋 Ejercicio

Agregar:

```text
Buscar alumno por nombre
```

```text
Eliminar alumno
```

```text
Modificar alumno
```

## 🗂️ Estructura

```text
actividad-06/
├── src/
│   └── main.cpp
├── Makefile
├── README.md
└── .gitignore
```

## 🚀 Compilar y ejecutar

```bash
make
./programa
```

## 🧠 Notas de implementación

- `buscarAlumno()` recorre el arreglo y devuelve el índice o `-1` si no existe.
- **Eliminar:** se desplazan los elementos desde `pos` hasta `cantidad - 1` una
  posición a la izquierda y luego se decrementa `cantidad`.
- **Modificar:** se busca el alumno por nombre y se reasignan sus valores.
- Se valida que existan alumnos antes de buscar/eliminar/modificar.

## 🖥️ Ejemplo de ejecución

```text
===== MENU =====
1 Registrar alumno
2 Mostrar todos los alumnos
3 Buscar alumno por nombre
4 Eliminar alumno
5 Modificar alumno
6 Salir
Selecciona una opcion: 3
Nombre a buscar: Ana

--- Alumno encontrado ---
Nombre: Ana
Edad: 20
Promedio: 9
```

## 👤 Autor

Karla Almaral — karlaracely.almaral@icloud.com

## 📄 Licencia

Uso académico.
