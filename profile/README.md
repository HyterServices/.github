<div align="center">

# HyterServices

**Desarrollo de software · Minecraft Plugins**

</div>

## Sobre la organización

HyterServices es una organización de desarrollo de software. Nuestro proyecto actual es **Stellar-Monitor**, una suite de plugins para redes de Minecraft (proxy BungeeCord y servidores Spigot) escrita en Java.

## Stellar-Monitor

Repositorio: [`HyterServices/Stellar-Monitor`](https://github.com/HyterServices/Stellar-Monitor)

- **API común (`stellar-api`):** modelos de proxy y servidor, bus de paquetes Pidgin sobre Redis Pub/Sub y Server Monitor.
- **Proxy (`stellar-proxy`):** plugin para BungeeCord con enrutamiento a hubs, modo de mantenimiento global y monitorización.
- **Spigot (`stellar-spigot`):** plugin para servidores Spigot con publicación del estado del servidor, comandos administrativos y detección de cambios de whitelist.
- **Tecnologías:** Java 8, Maven, Redis, Gson, Jedis, BungeeCord API y Bukkit/Spigot API.
- **Calidad y seguridad:** compilación y pruebas JUnit 5 en GitHub Actions, auditoría de dependencias con OSV, escaneo de secretos y revisión humana obligatoria antes de integrar cambios.

## Contribuciones

Las contribuciones externas a Stellar-Monitor se realizan mediante Fork + Pull Request. Consulta `CONTRIBUTING.md`, `SECURITY.md` y `CODE_OF_CONDUCT.md` en el repositorio del proyecto.

## Seguridad

Para reportar vulnerabilidades, sigue el proceso descrito en `SECURITY.md` del repositorio correspondiente. No publiques detalles sensibles en issues públicos.
