# SOP-001 — VPS Hardening

**Objetivo:** convertir un VPS Ubuntu LTS recién provisionado en un host seguro accesible solo vía Tailscale.
**Tiempo estimado:** 30-45 minutos.
**Pre-requisitos:** acceso SSH inicial root (provisto por DigitalOcean), cuenta Tailscale.

---

## Checklist

### 1. Conectar por primera vez como root

```bash
ssh root@<IP_VPS>
```

### 2. Actualizar el sistema

```bash
apt update && apt upgrade -y
apt install -y ufw fail2ban unattended-upgrades curl ca-certificates gnupg
```

### 3. Crear usuario `adrian` no-root

```bash
adduser adrian
usermod -aG sudo adrian
```

### 4. Copiar SSH key de root al nuevo usuario

```bash
rsync --archive --chown=adrian:adrian ~/.ssh /home/adrian
```

### 5. Probar login con el nuevo usuario (en una segunda terminal)

```bash
ssh adrian@<IP_VPS>
```

**Verificar acceso ANTES de seguir con el paso 6.**

### 6. Endurecer `sshd_config`

```bash
sudo nano /etc/ssh/sshd_config
```

Cambios:
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Reiniciar:
```bash
sudo systemctl restart ssh
```

### 7. Configurar ufw firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp comment 'SSH (temporal hasta Tailscale)'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw enable
sudo ufw status verbose
```

### 8. Instalar fail2ban (protección contra brute-force)

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo fail2ban-client status sshd
```

### 9. Habilitar updates automáticos de seguridad

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

### 10. Instalar Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
```

Anotar el nombre del nodo en el Tailscale admin panel.

### 11. Verificar acceso vía Tailscale

Desde otro dispositivo en el tailnet:
```bash
ssh adrian@<tailscale-hostname>
```

### 12. Cerrar SSH público (puerto 22 desde internet)

**Solo después de verificar el paso 11.**

```bash
sudo ufw delete allow 22/tcp
sudo ufw status
```

Ahora el VPS es accesible solo vía Tailscale.

### 13. Instalar Docker + Docker Compose

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker adrian
# Cerrar sesión y volver a entrar para que aplique el grupo docker
```

### 14. Verificación final

```bash
# Como adrian, desde otra sesión vía Tailscale:
docker run --rm hello-world
sudo ufw status verbose      # debe mostrar 22 ausente, solo 80/443
systemctl status fail2ban    # active
tailscale status              # connected
```

---

## Output esperado

- VPS accesible **solo** vía Tailscale SSH
- Puerto 22 cerrado al internet público
- Usuario `adrian` con sudo, root login deshabilitado
- Password auth deshabilitado (solo key)
- fail2ban protegiendo
- Updates de seguridad automáticos
- Docker + Compose listos para deployment

## Si algo sale mal

- **Perdiste acceso SSH:** DigitalOcean Console (web) sigue funcionando — entrar como root y revertir cambios en `sshd_config`.
- **Tailscale no conecta:** revisar `tailscale status`, re-ejecutar `tailscale up --ssh`, validar en admin panel que el nodo está aprobado.
- **ufw bloquea Tailscale:** `sudo ufw allow in on tailscale0`.
