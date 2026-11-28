# IPET N° 249 "Nicolás Copérnico" · Torre Informática (TP17)

- **Colegio:** IPET N° 249 "Nicolás Copérnico"
- **Especialidad:** Informática
- **Asignatura:** Laboratorio de Programación
- **Curso:** 6° G
- **Año:** 2026
- **Estudiante:** Agustín Rodríguez

## Créditos y Adaptación
Proyecto basado en el repositorio original de Icy Tower (`chavi362/Icy-Tower`).
Se adaptó la interfaz (`html/tower.html` y `css/tower.css`) aplicando la paleta institucional del colegio (bordó, amarillo, rojo y blanco), referencias al IPET N° 249 "Nicolás Copérnico" y a la Especialidad en Informática, junto con personalizaciones visuales de personajes y pantalla. Además, en `js/tower.js` se incorporó la función `updateInformaticaMilestone()` junto con la modificación en `updateScore()` para mostrar hitos temáticos de Informática por puntaje y otorgar una bonificación de +2 puntos al alcanzar cada hito.

## Enlaces del Proyecto
- **Versión publicada (GitHub Pages):** https://agustinineta.github.io/Ultimo-trabajo-17/html/tower.html
- **Repositorio de GitHub:** https://github.com/Agustinineta/Ultimo-trabajo-17
- **Video demostración:** https://drive.google.com/file/d/1VIDEO_DEMOSTRACION_TP17/view

## Controles e Instrucciones de Uso
- **Flecha Izquierda (`←`) / Flecha Derecha (`→`):** Desplazar el personaje hacia los lados.
- **Flecha Arriba (`↑`):** Saltar entre las plataformas.
- **Objetivo:** Ascender por los bloques sumando puntaje, superando los hitos de Informática (*Compilación*, *Algoritmos y Lógica*, *Estructuras de Datos*, *Redes y Bases de Datos* y *Producción / IPET 249*) y sumando +2 puntos por hito sin caer al fondo de la pantalla.

## Tabla de Uso de IA

| Herramienta | Objetivo | Prompt Exacto | Fundamentación (4 Reglas: Claridad, Contexto, Fundamentación y Solicitud de ejemplos) | Verificación / Pruebas |
| :--- | :--- | :--- | :--- | :--- |
| Gemini | Adaptar la interfaz (`html/tower.html` y `css/tower.css`) con la identidad y colores del IPET N° 249 | "Necesito adaptar `html/tower.html` y `css/tower.css` del juego Icy Tower para el TP17 del IPET N° 249 'Nicolás Copérnico' (6° G, Informática), aplicando bordó, amarillo, rojo y blanco y referencias al colegio sin romper rutas relativas ni el canvas. Dame el código completo listo para pegar y explicame brevemente qué cambia." | **Claridad:** indica el resultado concreto esperado. **Contexto:** especifica los archivos del proyecto, el juego base y la institución. **Fundamentación:** responde a la consigna del TP17 manteniendo rutas y el canvas funcionando. **Solicitud de ejemplos:** pide el código completo y una explicación breve. | Se guardaron los cambios en `html/tower.html` y `css/tower.css` y se abrió el juego en el navegador: se vieron los colores bordó, rojo, amarillo y blanco, la cabecera del IPET N° 249 y el canvas activo. |
| Gemini | Agregar hitos temáticos de Informática y bonificación de +2 puntos en `js/tower.js` | "En `js/tower.js` de Icy Tower quiero agregar una función que actualice un cartel de hitos de Informática según el puntaje y sume +2 puntos extra en ciertos hitos, manteniendo la lógica original de bloques y colisiones. Mostrame qué modificar y dame un ejemplo de cómo queda `updateScore()`." | **Claridad:** detalla exactamente la funcionalidad a incorporar. **Contexto:** ubica `js/tower.js` y la mecánica del puntaje. **Fundamentación:** busca cumplir la modificación lógica sin romper colisiones ni bloques. **Solicitud de ejemplos:** solicita ver cómo queda `updateScore()`. | Se probó jugando en el navegador subiendo entre bloques: se actualiza el cartel `#informatica-hito` según el puntaje y se suman +2 puntos al superar los hitos sin repetir el bonus. |
