# Analog Dread (Fabric, Minecraft Java 1.21.1)

- Item "Cinta VHS": clic derecho = evento de terror (cooldown 30 s). Con ella en la mano se activa el filtro VHS.
- Tecla V: activa/desactiva el filtro VHS (REC, escaneo, ruido, fecha/hora de cámara).
- Eventos aleatorios (más seguidos de noche): sonidos a tu espalda, mensajes de chat falsos, oscuridad + latido,
  y un "observador" lejano que desaparece cuando lo miras.
- De noche (cielo despejado sobre ti): un OJO GIGANTE cuelga del cielo, parpadea y te mira. Si lo miras de frente, la pantalla se enrojece.
- De noche: los mobs hostiles a menos de 32 bloques quedan helados (inmóviles, temblando, sin atacar) mirándote fijo. Wither y Warden no se ven afectados.
- Latidos lejanos por la noche.
- Comando de prueba (op): /analogdread evento

## Compilar
1. Descarga la plantilla oficial de Fabric (fabricmc.net/develop/template) para 1.21.1.
2. Copia `src/` de este proyecto encima de la plantilla (sobrescribe) y copia también `build.gradle` y `gradle.properties`.
3. Ejecuta `./gradlew build` (Java 21). El .jar queda en build/libs/.
