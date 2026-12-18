# VoidOpsDocker

**AdGuard Home**: bloqueo de anuncios, rastreo, malware y DNS cifrados para **toda la red de casa**, más su panel publicado por HTTPS detrás de Traefik en `https://adguard.web82.es`.

| Equipo | Papel | Cómo corre | Panel en la LAN |
|---|---|---|---|
| serverC (192.168.1.130) | **DNS principal** | este stack (Docker, `network_mode: host`) | `http://192.168.1.130:8053` |
| serverC2 (192.168.1.133) | DNS de reserva | servicio nativo `adguardhome` (no depende de Docker) | `http://192.168.1.133:8053` |

El router reparte por DHCP los dos DNS (.130 y .133) y no deja a ningún dispositivo usar otro DNS ni DNS cifrado (reglas de su filtro IP).

- `adguardhome`: DNS en el puerto 53 de serverC y panel en el 8053. Config en `conf/`, datos en `work/` (no van a Git).
- `adguard-panel`: nginx que publica el panel; si serverC no responde, sirve el de serverC2.
- `.ha-servicios`: en un failover, serverC2 solo levanta el panel (allí AdGuard ya corre de forma nativa).
- La configuración de bloqueo se cambia en el panel de serverC; `adguard-sync` (en serverC2, cada 10 min) la copia a la reserva.

## Puesta en marcha desde cero

1. `git clone … /mnt/raid0/adguard` en el servidor de Traefik y copia `.env.example` a `.env`.
2. Asegúrate de que el puerto 53 del host está libre (sin `systemd-resolved` escuchando).
3. Despliega (`docker compose up -d` o Portainer → Stacks → Repository). La primera vez abre `http://IP:3000` y haz el asistente, poniendo el panel en el puerto 8053.
4. En el router, pon la IP del servidor como DNS en el DHCP.

## Más repos de la familia OpsDocker

- [BlackOpsDocker](https://github.com/Anthonyx82/BlackOpsDocker): proxy inverso Traefik y monitorización.
- [MineOpsDocker](https://github.com/Anthonyx82/MineOpsDocker): Minecraft con Velocity, Pterodactyl y Dynmap.
- [CloudOpsDocker](https://github.com/Anthonyx82/CloudOpsDocker): tu propio «Google Drive» con Nextcloud.
- [MailOpsDocker](https://github.com/Anthonyx82/MailOpsDocker): servidor de correo con docker-mailserver.
- [VoidOpsDocker](https://github.com/Anthonyx82/VoidOpsDocker): bloqueo de anuncios en toda la red con AdGuard Home.
