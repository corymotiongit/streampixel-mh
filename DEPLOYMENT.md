# Guía de Despliegue en Internet - StreamPixel-MH

Esta guía explica cómo exponer el servidor StreamPixel-MH a internet para permitir acceso remoto.

## ⚠️ Consideraciones de Seguridad

Antes de exponer el servidor a internet:
- Implementa autenticación de usuarios
- Usa HTTPS/WSS con certificados SSL válidos
- Configura límites de conexión (`MaxPlayerCount`)
- Implementa rate limiting
- Mantén las dependencias actualizadas

## Opción 1: Túnel ngrok (Pruebas Rápidas)

### Ventajas
✅ Configuración en minutos  
✅ No requiere IP pública  
✅ HTTPS incluido  
✅ Ideal para demos y desarrollo

### Instalación

**Linux/macOS:**
```bash
# Descargar ngrok
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt update && sudo apt install ngrok

# Autenticarse (obtén token en https://dashboard.ngrok.com)
ngrok authtoken TU_TOKEN_AQUI
```

**Windows:**
1. Descarga ngrok desde https://ngrok.com/download
2. Extrae el archivo ZIP
3. Ejecuta `ngrok authtoken TU_TOKEN_AQUI` en CMD

### Uso

```bash
# 1. Inicia el servidor StreamPixel-MH
./start.sh 8080

# 2. En otra terminal, inicia ngrok
ngrok http 8080

# 3. Copia la URL pública que aparece (ej: https://abc123.ngrok.io)
# 4. Comparte esa URL para acceder al servidor
```

### Configuración Avanzada

**Túnel TCP para UE Streamer:**
```bash
# Terminal 1: Servidor HTTP/WebSocket
ngrok http 8080

# Terminal 2: Puerto para UE Streamer
ngrok tcp 8888
```

**ngrok.yml personalizado:**
```yaml
version: "2"
authtoken: TU_TOKEN_AQUI
tunnels:
  web:
    proto: http
    addr: 8080
    bind_tls: true
  streamer:
    proto: tcp
    addr: 8888
```

Ejecutar: `ngrok start --all`

## Opción 2: VPS/Cloud (Producción)

### Proveedores Recomendados
- **AWS EC2** - Escalable, global
- **DigitalOcean** - Simple, económico
- **Google Cloud** - Buen rendimiento
- **Azure** - Integración empresarial

### Pasos de Configuración

#### 1. Preparar el Servidor

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Instalar git
sudo apt install -y git

# Clonar repositorio
git clone https://github.com/corymotiongit/streampixel-mh.git
cd streampixel-mh
npm install
```

#### 2. Configurar Firewall

```bash
# Ubuntu/Debian con ufw
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 8888/tcp  # Puerto UE Streamer
sudo ufw enable
```

**AWS Security Group:**
- HTTP: Puerto 80, TCP, 0.0.0.0/0
- HTTPS: Puerto 443, TCP, 0.0.0.0/0
- Streamer: Puerto 8888, TCP, IP_DE_TU_UE

#### 3. Configurar SSL con Let's Encrypt

```bash
# Instalar certbot
sudo apt install -y certbot

# Obtener certificado (reemplaza tu-dominio.com)
sudo certbot certonly --standalone -d tu-dominio.com

# Certificados estarán en:
# /etc/letsencrypt/live/tu-dominio.com/fullchain.pem
# /etc/letsencrypt/live/tu-dominio.com/privkey.pem
```

#### 4. Configurar HTTPS en cirrus.js

Actualiza `cirrus.js` para usar HTTPS:

```javascript
const https = require('https');
const fs = require('fs');

// Cargar certificados SSL
const httpsOptions = {
  key: fs.readFileSync('/etc/letsencrypt/live/tu-dominio.com/privkey.pem'),
  cert: fs.readFileSync('/etc/letsencrypt/live/tu-dominio.com/fullchain.pem')
};

// Crear servidor HTTPS en lugar de HTTP
const httpsServer = https.createServer(httpsOptions, app);

// WebSocket server usa HTTPS
const streamerServer = new WebSocket.Server({ 
  server: httpsServer,
  path: '/ws'
});

httpsServer.listen(443, () => {
  logMessage(`HTTPS server listening on port 443`);
  // ...
});
```

También actualiza `config.json`:
```json
{
  "HttpPort": 443,
  "UseHTTPS": true,
  "publicIp": "tu-dominio.com",
  ...
}
```

#### 5. Ejecutar como Servicio con systemd

Crea `/etc/systemd/system/streampixel-mh.service`:

```ini
[Unit]
Description=StreamPixel-MH Pixel Streaming Server
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/streampixel-mh
ExecStart=/usr/bin/node cirrus.js
Restart=always
RestartSec=10
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=streampixel-mh

Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

Activar servicio:
```bash
sudo systemctl daemon-reload
sudo systemctl enable streampixel-mh
sudo systemctl start streampixel-mh

# Ver estado
sudo systemctl status streampixel-mh

# Ver logs
sudo journalctl -u streampixel-mh -f
```

## Opción 3: Cloudflare Tunnel (Túnel Persistente)

### Ventajas
✅ Gratis  
✅ DDoS protection incluida  
✅ No requiere abrir puertos  
✅ SSL automático

### Instalación

**Linux:**
```bash
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb
```

**Windows:**
Descarga desde https://github.com/cloudflare/cloudflared/releases

### Configuración

```bash
# 1. Autenticarse
cloudflared tunnel login

# 2. Crear túnel
cloudflared tunnel create streampixel-mh

# 3. Configurar DNS (reemplaza TU_TUNNEL_ID)
cloudflared tunnel route dns streampixel-mh stream.tu-dominio.com

# 4. Crear config.yml
mkdir -p ~/.cloudflared
cat > ~/.cloudflared/config.yml << EOF
tunnel: TU_TUNNEL_ID
credentials-file: /home/tu-usuario/.cloudflared/TU_TUNNEL_ID.json

ingress:
  - hostname: stream.tu-dominio.com
    service: http://localhost:8080
  - service: http_status:404
EOF

# 5. Ejecutar túnel
cloudflared tunnel run streampixel-mh
```

### Ejecutar como Servicio

```bash
sudo cloudflared service install
sudo systemctl start cloudflared
sudo systemctl enable cloudflared
```

## Opción 4: Reverse Proxy con Nginx

Si ya tienes un servidor web, usa Nginx como proxy:

```nginx
# /etc/nginx/sites-available/streampixel-mh
server {
    listen 80;
    server_name stream.tu-dominio.com;

    # Redirigir HTTP a HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name stream.tu-dominio.com;

    ssl_certificate /etc/letsencrypt/live/tu-dominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tu-dominio.com/privkey.pem;

    # Configuración SSL moderna
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # Proxy para archivos estáticos
    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Proxy para WebSocket
    location /ws {
        proxy_pass http://localhost:8080/ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts para conexiones largas
        proxy_connect_timeout 7d;
        proxy_send_timeout 7d;
        proxy_read_timeout 7d;
    }
}
```

Activar:
```bash
sudo ln -s /etc/nginx/sites-available/streampixel-mh /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## Configuración de Unreal Engine para Acceso Remoto

Cuando el servidor está en internet, configura UE así:

```bash
# Si usas VPS con IP pública
YourProject.exe -PixelStreamingIP=tu-ip-publica -PixelStreamingPort=8888

# Si usas dominio
YourProject.exe -PixelStreamingIP=stream.tu-dominio.com -PixelStreamingPort=8888

# Con ngrok TCP tunnel
YourProject.exe -PixelStreamingIP=0.tcp.ngrok.io -PixelStreamingPort=12345
```

## Monitoreo y Logs

### Ver logs en tiempo real
```bash
# systemd
sudo journalctl -u streampixel-mh -f

# logs locales
tail -f logs/cirrus-$(date +%Y-%m-%d).log
```

### Monitoreo de recursos
```bash
# Uso de CPU/RAM
htop

# Conexiones activas
netstat -an | grep :8080

# Tráfico de red
iftop
```

## Optimización para Producción

### 1. Configurar PM2 (alternativa a systemd)

```bash
# Instalar PM2
sudo npm install -g pm2

# Iniciar servidor
pm2 start cirrus.js --name streampixel-mh

# Auto-start en boot
pm2 startup
pm2 save

# Monitoreo
pm2 monit
pm2 logs streampixel-mh
```

### 2. Limitar Conexiones

En `config.json`:
```json
{
  "MaxPlayerCount": 10,
  "StreamerPort": 8888,
  ...
}
```

### 3. Configurar TURN Server (para NAT difícil)

Instala coturn:
```bash
sudo apt install coturn

# Editar /etc/turnserver.conf
realm=tu-dominio.com
listening-port=3478
external-ip=TU_IP_PUBLICA
```

Actualiza `config.json`:
```json
{
  "peerConnectionOptions": {
    "iceServers": [
      {
        "urls": ["stun:stun.l.google.com:19302"]
      },
      {
        "urls": ["turn:tu-dominio.com:3478"],
        "username": "user",
        "credential": "password"
      }
    ]
  }
}
```

## Troubleshooting

### El cliente no se conecta
1. Verifica firewall: `sudo ufw status`
2. Verifica puerto abierto: `netstat -tuln | grep 8080`
3. Prueba localmente: `curl http://localhost:8080/health`

### WebSocket falla
1. Verifica logs del navegador (F12)
2. Asegúrate de usar `wss://` si el sitio es HTTPS
3. Verifica que el proxy permita Upgrade headers

### UE no se conecta
1. Verifica que el puerto 8888 esté abierto
2. Revisa logs del servidor: `tail -f logs/cirrus-*.log`
3. Confirma IP/hostname correcto en UE

## Comparación de Opciones

| Opción | Costo | Complejidad | Rendimiento | Uso |
|--------|-------|-------------|-------------|-----|
| ngrok | Gratis/Pago | Muy Baja | Bueno | Desarrollo/Demos |
| Cloudflare Tunnel | Gratis | Baja | Muy Bueno | Producción |
| VPS | $5-50/mes | Media | Excelente | Producción |
| Nginx Reverse Proxy | Gratis* | Alta | Excelente | Producción |

*Requiere servidor existente

## Recomendación

- **Pruebas/Demos**: ngrok
- **Producción pequeña**: Cloudflare Tunnel
- **Producción profesional**: VPS + SSL + systemd
- **Alto tráfico**: VPS + Nginx + Load Balancer

---

¿Necesitas ayuda con alguna configuración específica? Abre un issue en el repositorio.
