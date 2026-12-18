# VoidOpsDocker — bloqueo de anuncios y rastreo en toda la red de casa

[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) en Docker como **DNS de toda la casa**: los anuncios, el
rastreo, el malware y el phishing se resuelven a `0.0.0.0` antes de llegar al dispositivo (móvil, tele, portátil, consola…),
sin instalar nada en ellos. Lleva su **panel por HTTPS detrás de Traefik** y una **segunda instancia de reserva** que se
mantiene sincronizada, para que la casa no se quede sin DNS si el principal cae.

La guía completa, con capturas y lo que me salió mal, está en
<https://www.web82.es/html/SysAdmin/adguard.html>.

## Cómo funciona

```
móvil / tele / portátil ──DHCP──► el router reparte DOS DNS: principal + reserva
                                   │
              ┌────────────────────┴───────────────────┐
              ▼                                        ▼
   AdGuard principal (Docker,              AdGuard de reserva (servicio nativo,
   network_mode: host, :53)                no depende de Docker, :53)
              │         ▲  scripts/adguard-sync (API, cada 10 min)  │
              └─────────┴─────────────────────────────┘
                     │  DNS sobre HTTPS (Quad9 + Google, en paralelo)
                     ▼
                  Internet
```

| Pieza | Función |
|---|---|
| `adguardhome` | AdGuard Home. DNS en el puerto 53 del host (`network_mode: host`, así ve la IP real de cada dispositivo); panel en el 8053. |
| `adguard-panel` | nginx que publica el panel por HTTPS con Traefik. Si el principal no responde, sirve el de la reserva. |
| Reserva | AdGuard Home instalado como servicio del sistema en otro equipo, **sin Docker** (el DNS no debería depender de Docker). |
| `scripts/adguard-sync` | Copia a la reserva listas, reglas, servicios bloqueados y DNS de salida usando la API. |

## Requisitos

- Docker con compose v2 y un **Traefik** en la red externa `web` con un certresolver `myresolver`
  (por ejemplo [BlackOpsDocker](https://github.com/Anthonyx82/BlackOpsDocker)).
- El **puerto 53 libre** en el host (en Ubuntu/Debian, `systemd-resolved` suele ocuparlo: desactiva su *stub listener*).
- Acceso al DHCP de tu router para cambiar los DNS que reparte.

## Puesta en marcha desde cero

1. `git clone https://github.com/Anthonyx82/VoidOpsDocker.git /mnt/raid0/adguard` y `cp .env.example .env` (dominio del panel y ruta).
2. Crea las carpetas de datos: `mkdir -p conf work`. **No van a Git** (`conf/` guarda tu contraseña y tu configuración).
3. Arranca: `docker compose --env-file .env up -d`. La primera vez abre `http://IP_DEL_SERVIDOR:3000`, haz el asistente
   y pon el **panel en el puerto 8053** y el DNS en el 53.
4. Ajusta `nginx.conf` con las IP de tu principal y de tu reserva, y crea el registro DNS del panel (el certificado lo pide Traefik).
5. En el panel: **Filtros → Listas de bloqueo** y **Configuración → Ajustes DNS** (ver abajo).
6. En el router, **reparte por DHCP los dos DNS** (principal y reserva). Los dispositivos lo cogen al renovar la IP
   (reconectar el wifi o, como mucho, 24 horas).
7. Comprueba: `dig @IP_PRINCIPAL doubleclick.net +short` debe responder `0.0.0.0`.

## Ajustes que uso

**Listas** (≈574 000 reglas, actualización cada 12 h):

| Lista | URL |
|---|---|
| AdGuard DNS filter | `https://adguardteam.github.io/HostlistsRegistry/assets/filter_1.txt` |
| HaGeZi Pro (anuncios, rastreo, telemetría) | `https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt` |
| HaGeZi Threat Intelligence (malware, phishing) | `https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/tif.mini.txt` |
| HaGeZi DNS cifrado (evita que se salten el bloqueo) | `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/doh.txt` |
| HaGeZi rastreo nativo Xiaomi (si tienes una tele Xiaomi) | `https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/native.xiaomi.txt` |

**DNS de salida:** `https://dns10.quad9.net/dns-query` y `https://dns.google/dns-query` en modo **paralelo**
(la variante `dns10` de Quad9 no filtra: el filtrado ya lo hace AdGuard). Caché grande y **optimista** (responde al instante
desde la caché y la refresca por detrás). **Límite de peticiones a 0**: el de por defecto se aplica por IP o por red y
frenaría a toda la casa cuando varios dispositivos consultan a la vez. Navegación segura (Safe Browsing) activada.
Si tu operador bloquea IP de Cloudflare durante los partidos de fútbol (en España pasa), no uses `1.1.1.1` como DNS de salida.

**Reglas propias:** permite (`@@||tudominio.com^`) tus propios dominios y los servicios de los que dependan tus scripts.

## Que nadie se salte el bloqueo

Un móvil con DNS fijo `8.8.8.8` o con «DNS privado» (DoT) se salta AdGuard. Se cierra en el router, con reglas del
**filtro IP** (LAN → WAN):

- Los servidores (un rango pequeño, por ejemplo `192.168.1.128/29`) pueden usar cualquier DNS.
- El resto **no puede** usar el puerto 53 hacia fuera, ni DNS sobre TLS (853), ni DoH (443) hacia las IP de Google,
  Cloudflare, Quad9 y AdGuard. O usa AdGuard, o no resuelve.

Las reglas son específicas de cada router. Los DNS que reparte el DHCP y el rango de IP de los servidores
(**fuera** del rango de reparto) deben estar bien configurados: si el router se reinicia o se resetea, **comprueba que
siguen ahí** (a mí se me perdieron y no me enteré; mira `scripts/` y la guía).

## Reserva y sincronización

Instala AdGuard Home en un segundo equipo como servicio (ver la documentación de AdGuard), con el **mismo usuario y contraseña**
del panel, y copia el script y el temporizador:

```bash
sudo install -m 700 scripts/adguard-sync /usr/local/sbin/adguard-sync
sudo install -m 644 scripts/systemd/adguard-sync.* /etc/systemd/system/
sudo install -m 600 /dev/null /etc/adguard-sync.pass && sudoedit /etc/adguard-sync.pass   # escribe ahí la contraseña del panel
sudo systemctl daemon-reload && sudo systemctl enable --now adguard-sync.timer
sudo ADGUARD_ORIG=http://IP_PRINCIPAL:8053 ADGUARD_PASSWORD_FILE=/etc/adguard-sync.pass /usr/local/sbin/adguard-sync --dry-run
```

Edita `ADGUARD_ORIG` en `adguard-sync.service`. Los cambios se hacen **siempre en el principal**.

## Vigilancia

Comprueba que AdGuard responde (un monitor DNS de Uptime Kuma contra cada instancia sirve) **y que los dispositivos lo usan de verdad**:
en el panel de control mira «Clientes principales». Si solo salen tus servidores, el router no está repartiendo el DNS.

## Límites

- **Los anuncios de YouTube, Twitch, Instagram o Spotify** salen de los mismos dominios que el contenido: el bloqueo por DNS no los quita.
- Sin IPv6 en mi red; si la tuya lo tiene, revisa que el router no reparta otro DNS por IPv6.
- Un dispositivo con DNS fijo hacia el propio router usa el DNS del operador sin filtro.

## Más repos de la familia OpsDocker

- [BlackOpsDocker](https://github.com/Anthonyx82/BlackOpsDocker): proxy inverso Traefik y monitorización.
- [MineOpsDocker](https://github.com/Anthonyx82/MineOpsDocker): Minecraft con Velocity, Pterodactyl y Dynmap.
- [CloudOpsDocker](https://github.com/Anthonyx82/CloudOpsDocker): tu propio «Google Drive» con Nextcloud.
- [MailOpsDocker](https://github.com/Anthonyx82/MailOpsDocker): servidor de correo con docker-mailserver.
- [VoidOpsDocker](https://github.com/Anthonyx82/VoidOpsDocker): bloqueo de anuncios en toda la red con AdGuard Home.

## Licencia

MIT.
