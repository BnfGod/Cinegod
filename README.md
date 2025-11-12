# 🎬 Proyecto CINE — Actividad 2 (D08)

Este proyecto simula la gestión de un cine, incluyendo la administración de salas, películas, horarios, clientes y asientos disponibles.  
El objetivo es organizar y controlar las funciones que se proyectan en distintas salas, verificando que cada cliente pueda reservar un asiento en la película y horario correctos.

---

## 🏗️ Estructura del Sistema

### **Cine**
- Contiene:
  - `salas[7]` — Un total de 7 salas de proyección.
  - `clientes[2800]` — Capacidad máxima de clientes registrados.
  - `peliculas[35]` — Lista de películas disponibles para asignar a las salas.

---

### **Sala**
- Atributos:
  - `película` — Película que se proyecta en la sala.
  - `horarios[5]` — Hasta 5 horarios diferentes por sala.
  - `asientos` — Asientos disponibles para cada horario.
  - `contExposiciones` — Contador de funciones proyectadas.

Cada sala puede mostrar hasta 5 funciones de una misma película en distintos horarios.

---

### **Pelicula**
- Atributos:
  - `nombre`
  - `duracion`
  - `director`
  - `horario`
  - `sala`

Las películas pueden asignarse a diferentes salas, respetando sus horarios y duración.

---

### **Cliente**
- Atributos:
  - `id`
  - `nombre`
  - `pelicula`
  - `horario`
  - `asiento`
  - `sala`

Cada cliente puede reservar un asiento en una sala, siempre y cuando la película seleccionada coincida con la que se está proyectando en esa sala.

---

### **Asiento**
- Atributos:
  - `cliente` — Representa al cliente que ocupa ese asiento.

---

## ✅ Reglas del Sistema
- Antes de confirmar una reserva, el sistema **comprueba que la sala seleccionada proyecte la misma película** que el cliente desea ver.
- Cada sala puede tener **hasta 5 horarios** disponibles para una misma película.
- Los clientes solo pueden ocupar asientos disponibles en el horario correspondiente.

---

## 📦 Objetivo del Proyecto
Implementar una simulación de gestión cinematográfica con:
- Control de disponibilidad de asientos.
- Verificación de coincidencia entre película y sala.
- Administración de múltiples horarios por sala.

---

## ⚙️ Compilación (Ejemplo con CMake)

```bash
mkdir build
cd build
cmake ..
cmake --build .

## Antes Compilado en DevC++