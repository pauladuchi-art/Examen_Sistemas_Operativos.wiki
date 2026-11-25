```markdown
# 01 - Servidor DNS (BIND / named)

## 01. Arquitectura y Requisitos
* **Rol del Servicio:** Resolución de nombres interna para la zona directa `gualan-duchi.lab`.
* **Paquetes Instalados:** `bind`, `bind-utils`
* **Puerto Utilizado:** `53` (TCP/UDP)
* **Archivos Clave y Respaldos:**
  * Configuración principal: `/etc/named.conf` (Respaldo: `/root/backups_interciclo/named.conf.bak_...`)
  * Archivo de zona directa: `/var/named/gualan-duchi.lab.zone`

## 02. Despliegue y Configuración

### Instalación y Respaldo Previo
```bash
sudo dnf install -y bind bind-utils
sudo cp -p /etc/named.conf /root/backups_interciclo/named.conf.bak_$(date +%d%m%Y_%H%M%S)