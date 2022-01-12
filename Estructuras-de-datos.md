# Estructuras de datos

## Jugador
* socketId: id del socket al conectarse a /sala o /mapa. io.sockets.get(id) para obtener el socket por id
* usuario: el usuario mongoose
* nombreSala: el id de usuario mongoose creador de la sala. "SIN_SALA" si no está en ninguna
* numero: el numero de jugador al iniciar el juego

## Sala
* participantes: vector con Jugadores (ver arriba)

## Teg
* jugadores: vector de Jugador
* turno: objeto que ordena jugadores habilitados y fases
* paises: vector de paises. sirve como mazo
* cartas: cartas globales. sirve como mazo
* conectados: jugadores conectados ahora. valida el inicio del juego

# Estructuras en socketio
* jugadoresSala / Mapa: objeto con socket.id como clave y Jugador como valor
* salas: objeto con id de Jugador mongoose creador, Sala como valor
* juegos: objeto con id de Jugador  mongoose creador, Teg como valor