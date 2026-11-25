# 00 - Entorno Base, Conectividad y Gestión de Respaldos

## 01. Arquitectura y Requisitos
* **Sistema Operativo:** CentOS Stream 10 (Kernel 6.12) sobre VirtualBox.
* **Hostname:** `srv-gualan-duchi`
* **Configuración de Red:** Adaptador en Modo Puente (*Bridge*) en interfaz `enp0s3` (segmento LAN local).
* **Directorio de Respaldos:** `/root/backups_interciclo/`

## 02. Despliegue y Configuración

### Personalización del Hostname
```bash
sudo hostnamectl set-hostname srv-gualan-duchi
exec bash
hostnamectl
```

> **[AQUÍ VA LA IMAGEN 1: Captura de `sudo hostnamectl set-hostname srv-gualan-duchi`]**
> **[AQUÍ VA LA IMAGEN 2: Captura de la salida completa de `hostnamectl`]**

### Verificación de Red y Salida a Internet
```bash
ip -4 -br addr show
ip route
ping -c 10 8.8.8.8
```

> **[AQUÍ VA LA IMAGEN 3: Captura de `ip -4 -br addr show` y `ip route`]**
> **[AQUÍ VA LA IMAGEN 4: Captura del `ping -c 10 8.8.8.8` con 0% packet loss]**

### Gestión de Respaldos Previos
```bash
sudo mkdir -p /root/backups_interciclo
sudo cp -p /etc/hosts /root/backups_interciclo/hosts_$(date +%d%m%Y_%H%M%S).bak
sudo ls -lh /root/backups_interciclo/
```

> **[AQUÍ VA LA IMAGEN 5: Captura de la creación de `/root/backups_interciclo` y el archivo `hosts_...bak`]**

## 03. Aseguramiento Seguridad SELinux / Firewall
* **SELinux:** Mantenido en modo estricto (`Enforcing`) desde el arranque del sistema.
* **Firewalld:** Activo por defecto, permitiendo únicamente el tráfico explícitamente autorizado por servicio.
* **Control de Privilegios:** El directorio `/root/backups_interciclo/` quedó protegido bajo propiedad exclusiva de `root` (`drwx------`).

## 04. Pruebas de Aceptación y Troubleshooting
* **Prueba de Conectividad:** 10 paquetes enviados y 10 recibidos hacia `8.8.8.8` (0% pérdida).
* **Incidente Resuelto:** Al intentar listar `/root/backups_interciclo/` desde el usuario estándar `sgualan`, el sistema devolvió `Permiso denegado`. Se resolvió elevando privilegios mediante `sudo ls -lh /root/backups_interciclo/` y trabajando bajo sesión administrativa controlada (`sudo -i`).