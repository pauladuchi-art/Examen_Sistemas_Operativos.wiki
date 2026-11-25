# 00 - Entorno Base, Conectividad y Gestión de Respaldos

## 01. Arquitectura y Requisitos
* **Sistema Operativo:** CentOS Stream 10 (Kernel 6.12) sobre VirtualBox.
* **Hostname:** `srv-gualan-duchi`
* **Configuración de Red:** Adaptador en Modo Puente (*Bridge*) en interfaz `enp0s3` (segmento LAN local).
* **Directorio de Respaldos:** `/root/backups_interciclo/`

## 02. Despliegue y Configuración

### Personalización del Hostname
Se asignó el identificador del grupo para reflejar la autoría en el prompt del sistema:
```bash
sudo hostnamectl set-hostname srv-gualan-duchi
exec bash
hostnamectl