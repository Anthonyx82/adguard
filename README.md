# adguard-panel

Publica por HTTPS, detrás de Traefik, el panel de **AdGuard Home**: el bloqueo de anuncios y rastreo de toda la red de casa.

AdGuard Home **no va en Docker**: es un servicio del sistema en dos equipos, para que el DNS de la casa no dependa de Docker ni de este servidor.

| Equipo | Papel | Panel en la LAN |
|---|---|---|
| serverM (192.168.1.132) | principal | `http://192.168.1.132:8053` |
| serverC2 (192.168.1.133) | reserva | `http://192.168.1.133:8053` |

Este stack es solo un nginx que reenvía `https://adguard.web82.es` al principal y, si no responde, a la reserva. El acceso pide el usuario y la contraseña de AdGuard.

Los cambios se hacen en el panel de serverM: `adguard-sync` (en serverM, cada 10 min) los copia a serverC2.

## Puesta en marcha desde cero

1. Instala AdGuard Home en los equipos que harán de DNS y deja su panel en el puerto 8053.
2. Copia este repo en el servidor de Traefik: `git clone … /mnt/raid0/adguard-panel`.
3. Ajusta las IPs de `nginx.conf` y copia `.env.example` a `.env` con tu dominio.
4. Crea el registro DNS del dominio apuntando a tu servidor.
5. Despliega: `docker compose up -d`, o en Portainer *Stacks → Add stack → Repository* con `docker-compose.yml`.
