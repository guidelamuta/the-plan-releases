<img src="assets/the-plan-icon.png" width="96" align="right" alt="">

# El Plan

**Planes de rodaje para cine y TV en el Mac: gratuito, abierto y automatizado.**
Hojas de desglose, tablero de tiras, calendario, mapa de jornadas e informes, con el trabajo pesado hecho para
usted: guiones leídos en escenas y elementos (incluso PDF escaneados), conflictos encontrados solos, órdenes
del día armadas a partir del plan, revisiones del guion comparadas escena por escena, tiempo, luz del día y el
hospital más cercano a cada locación.

*macOS 14 (Sonoma) o más nuevo · Mac con chip Apple*

[English](README-EN.md) · [Português](README.md) · [Historial de versiones](CHANGELOG.md)

![El Plan](assets/the-plan.png)

El Plan hace el plan de rodaje de principio a fin: hojas de desglose con los elementos de cada
escena, el tablero de tiras con jornadas y franjas, el calendario, el mapa de jornadas, los
conflictos, órdenes del día armadas a partir del plan, informes y el diseño de las tiras. Importa guiones (`.fdx`, PDF) y desgloses (`.sex`). Todo
funciona en su Mac.

**Lo que lo hace diferente:**

- **Conflictos, encontrados para usted:** un actor citado un día en que no puede, menores de noche, nocturna seguida de una jornada temprana, demasiadas locaciones en un día, esperas largas entre las jornadas de un actor, hojas fuera del plan. Los límites los pone usted.
- **Órdenes del día armadas a partir del plan:** escenas hora por hora, llamados del reparto, contactos, salida y puesta del sol, pronóstico del tiempo, el hospital más cercano. Ármelas como ladrillos en una cuadrícula, parta de una plantilla, emita versiones y vea qué cambió desde la última.
- **Guiones leídos para usted:** importe un guion en Final Draft o PDF, incluso escaneado, y revise el reparto, la atrezo, los vehículos y los demás elementos encontrados en cada escena. Aprende de sus elecciones.
- **Nuevas versiones del guion sin rehacer el trabajo:** importe una revisión del guion y vea, escena por escena, qué entró, qué salió y qué cambió antes de aplicarla.
- **El guion siempre a mano:** cada versión importada se guarda para leer escena por escena, junto a su hoja y su jornada, con los cambios marcados y los elementos citados que faltan en la hoja.
- **Locaciones y mapas:** direcciones, tiempos en auto desde la base y las urgencias más cercanas a cada locación.
- **Tiempo y luz del día:** salida y puesta del sol de cada jornada, calculadas en su Mac, y el pronóstico con aviso de lluvia en el calendario.
- **Versiones en las que se puede confiar:** compare dos versiones en colores, vea dos tableros de tiras lado a lado, publique versiones numeradas en una carpeta para el equipo, con copias de seguridad automáticas cada hora y cada día.
- **Varias ventanas y planes:** cualquier pantalla en su propia ventana, para dos monitores, todas mostrando el mismo plan; varios planes abiertos a la vez, cada uno en su ventana.
- **Hecho para el papel y para la pantalla:** informes en un aspecto claro para imprimir u oscuro para leer en el teléfono, con colores de tira que siguen la luz de la escena.
- **Storyboard dibujado en su Mac:** un cuadro para cada plano, dibujado a partir de lo que muestra el plano por un modelo gratuito que funciona en el propio Mac (descargado una vez), con personajes que mantienen la misma cara en todos los cuadros.
- **Armar Plan:** un borrador del plan de rodaje según sus prioridades (locación, reparto, día/noche) y cuánto cabe en un día, en un tablero de tiras nuevo para compararlo con el suyo.
- **Fin de Jornada:** lo que se rodó cada día y los horarios reales, ya llenos con los de la orden del día para que usted escriba solo lo que fue distinto, con las horas trabajadas.
- **Un sitio para el equipo:** **Archivo → Publicar…** hace páginas con las órdenes del día, las jornadas y los PDF, fáciles de leer en el móvil; si quiere, póngalas en internet, cerradas con contraseña, en su propia cuenta gratuita de Cloudflare.
- **Equipos por Departamento** y una **marca de agua** en todo PDF, con la producción, la versión y la fecha.
- **Tres idiomas, un archivo:** español, inglés y portugués, con un manual completo dentro de la app. Cambie el idioma y el mismo plan lo acompaña.
- **Privado por principio:** sin cuenta. Su plan queda en una carpeta en su Mac y solo sale de él si usted publica un sitio del equipo, cerrado con contraseña; los mapas y el clima reciben solo la dirección o las coordenadas que usted dé.

**Descargar:** [versión 2026.12.28-2 (.dmg)](https://github.com/guidelamuta/the-plan-releases/releases/download/v2026.12.28-2/the-plan-2026.12.28-2.dmg) · el código fuente está al lado, en la
[página de la versión](https://github.com/guidelamuta/the-plan-releases/releases/latest).

**Instalar:** abra el `.dmg` y arrastre **The Plan** a **Applications**. La primera vez macOS lo bloquea, porque la app no
tiene firma paga de Apple: vaya a **Ajustes del Sistema → Privacidad y Seguridad** y haga clic en
**Abrir de Todos Modos**. macOS también puede bloquear el propio `.dmg`, antes de la app: permita los dos del mismo modo.
O, para la app, en Terminal: `xattr -dr com.apple.quarantine "/Applications/The Plan.app"`.

**Actualizaciones:** la app busca una versión nueva una vez al día y pregunta antes de instalar (se
puede desactivar en **El Plan → Ajustes…**).

**Manual:** en la app, en **Ayuda → Manual de El Plan**.

**Problemas e ideas:** **Ayuda → Informar de un Problema…** abre un
[informe nuevo](https://github.com/guidelamuta/the-plan-releases/issues) con las versiones completadas. Por
favor, no adjunte planes ni guiones: tienen datos privados de la producción.

**Apoyo:** El Plan es y seguirá siendo gratuito, sin nada bloqueado. Si le ayuda, puede
[apoyar con un café](https://buymeacoffee.com/guidelamuta).

---

El Plan © 2026 Guilherme Delamuta · software libre bajo la Licencia Pública General Affero GNU (AGPL),
versión 3 ([LICENSE](LICENSE)); sin garantía. Las actualizaciones automáticas usan Sparkle (licencia MIT);
el dibujo en el Mac usa Flux2Kit, swift-transformers, swift-huggingface, swift-jinja y los paquetes Swift de Apple
(Apache-2.0), MLX, yyjson y EventSource (MIT), y el modelo FLUX.2 [klein] 4B (Apache-2.0).
El Plan es un programa independiente, sin relación con los fabricantes de otros programas cuyos formatos de
archivo lee, ni respaldado por ellos.
