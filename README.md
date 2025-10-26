# 🎮 Tic Tac Toe - Juego del Tres en Raya

Un juego clásico de Tres en Raya (Tic Tac Toe) desarrollado con React y Vite. Este proyecto incluye funcionalidades modernas como persistencia de datos en localStorage y efectos visuales con confetti.

## 📋 Descripción

Este es un juego interactivo de Tres en Raya donde dos jugadores (❌ y ⚪) se turnan para marcar espacios en un tablero de 3×3. El primer jugador que consiga alinear tres de sus símbolos en horizontal, vertical o diagonal gana la partida.

### ✨ Características

- **Interfaz intuitiva**: Diseño limpio y fácil de usar
- **Persistencia de datos**: El estado del juego se guarda automáticamente en localStorage, permitiendo continuar la partida después de cerrar el navegador
- **Detección de ganador**: Verifica automáticamente todas las combinaciones ganadoras posibles
- **Detección de empate**: Identifica cuando el tablero está lleno sin ganador
- **Efectos visuales**: Animación de confetti cuando hay un ganador
- **Modal de resultado**: Muestra un modal con el ganador o si hay empate
- **Reinicio de partida**: Botón para comenzar una nueva partida en cualquier momento
- **Indicador de turno**: Visualización clara de qué jugador debe realizar el próximo movimiento

## 🛠️ Tecnologías Utilizadas

- **React 18**: Biblioteca principal para la interfaz de usuario
- **Vite**: Herramienta de construcción y desarrollo rápido
- **Canvas Confetti**: Librería para efectos visuales de celebración
- **LocalStorage API**: Para persistencia de datos del juego
- **CSS3**: Para estilos personalizados

## 📁 Estructura del Proyecto

```
02-tic-tac-toe/
├── src/
│   ├── components/
│   │   ├── Square.jsx          # Componente de casilla individual
│   │   └── WinnerModal.jsx     # Modal para mostrar el resultado
│   ├── logic/
│   │   ├── board.js            # Lógica del tablero y verificación de ganador
│   │   └── storage/
│   │       └── index.js        # Funciones para localStorage
│   ├── App.jsx                 # Componente principal
│   ├── constants.js            # Constantes del juego (turnos y combinaciones)
│   ├── App.css                 # Estilos del componente principal
│   └── main.jsx                # Punto de entrada de la aplicación
├── public/                     # Archivos públicos estáticos
├── index.html                  # HTML principal
├── package.json                # Dependencias y scripts
└── vite.config.js             # Configuración de Vite
```

## 🚀 Instalación y Uso

### Prerrequisitos

- Node.js (versión 14 o superior)
- npm o yarn

### Pasos de instalación

1. Clona el repositorio:
```bash
git clone <url-del-repositorio>
```

2. Navega al directorio del proyecto:
```bash
cd 02-tic-tac-toe
```

3. Instala las dependencias:
```bash
npm install
```

4. Inicia el servidor de desarrollo:
```bash
npm run dev
```

5. Abre tu navegador en `http://localhost:5173` (o el puerto que indique Vite)

### Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run preview` - Previsualiza la construcción de producción
- `npm run lint` - Ejecuta el linter para verificar el código

## 🎯 Cómo Jugar

1. El jugador ❌ siempre comienza
2. Haz clic en cualquier casilla vacía para marcar tu turno
3. Los jugadores se alternan entre ❌ y ⚪
4. El primer jugador en conseguir tres símbolos en línea (horizontal, vertical o diagonal) gana
5. Si se llenan todas las casillas sin un ganador, el juego termina en empate
6. Haz clic en "Empezar de Nuevo" para reiniciar la partida

## 🧠 Lógica del Juego

El juego implementa:

- **Verificación de 8 combinaciones ganadoras**:
  - 3 horizontales
  - 3 verticales
  - 2 diagonales

- **Estado del juego**: Gestión mediante React hooks (useState)
- **Almacenamiento persistente**: Guarda el tablero y el turno actual en localStorage
- **Validaciones**: Evita movimientos en casillas ocupadas o después de que el juego termine


## 👤 Autor

Desarrollado como parte del aprendizaje de React

---

¡Disfruta jugando al Tres en Raya! 🎉