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

<img width="865" height="68" alt="image" src="https://github.com/user-attachments/assets/33722d99-c98a-4619-b7e6-555e41493811" />> 

<img width="594" height="393" alt="image" src="https://github.com/user-attachments/assets/a9df39f5-9c56-43ae-adb4-f9fb721d22ce" />> 

### Verificación de Red y Salida a Internet
```bash
ip -4 -br addr show
ip route
ping -c 10 8.8.8.8
```

<img width="757" height="212" alt="image" src="https://github.com/user-attachments/assets/9cec4598-fb38-424f-8300-eeb071cedef2" />

<img width="975" height="513" alt="image" src="https://github.com/user-attachments/assets/36a9e0f5-98ec-4e94-9e0e-995150543318" />

### Gestión de Respaldos Previos
```bash
sudo mkdir -p /root/backups_interciclo
sudo cp -p /etc/hosts /root/backups_interciclo/hosts_$(date +%d%m%Y_%H%M%S).bak
sudo ls -lh /root/backups_interciclo/
```

<img width="975" height="196" alt="image" src="https://github.com/user-attachments/assets/8d94aa42-330d-4d28-9da9-847322a60bb1" />

## 03. Aseguramiento Seguridad SELinux / Firewall
* **SELinux:** Mantenido en modo estricto (`Enforcing`) desde el arranque del sistema.
* **Firewalld:** Activo por defecto, permitiendo únicamente el tráfico explícitamente autorizado por servicio.
* **Control de Privilegios:** El directorio `/root/backups_interciclo/` quedó protegido bajo propiedad exclusiva de `root` (`drwx------`).

## 04. Pruebas de Aceptación y Troubleshooting
* **Prueba de Conectividad:** 10 paquetes enviados y 10 recibidos hacia `8.8.8.8` (0% pérdida).
* **Incidente Resuelto:** Al intentar listar `/root/backups_interciclo/` desde el usuario estándar `sgualan`, el sistema devolvió `Permiso denegado`. Se resolvió elevando privilegios mediante `sudo ls -lh /root/backups_interciclo/` y trabajando bajo sesión administrativa controlada (`sudo -i`).