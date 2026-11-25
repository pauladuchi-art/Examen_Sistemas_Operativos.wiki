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
```

<img width="975" height="348" alt="image" src="https://github.com/user-attachments/assets/01fc28ac-6ffa-413b-892f-55315ac86f2e" />

<img width="975" height="240" alt="image" src="https://github.com/user-attachments/assets/1c9a95b1-ce10-43cc-8230-c30565e9ed92" />

### Definición de Zona y Registros DNS
En `/etc/named.conf` se declaró la zona maestra `gualan-duchi.lab` y en `/var/named/gualan-duchi.lab.zone` se configuraron los registros **NS** y **A** apuntando a la IP del servidor:
* `ns1.gualan-duchi.lab` -> Registro `A` (Servidor DNS)
* `web.gualan-duchi.lab` -> Registro `A` (Servidor Web Apache)
* `ssh.gualan-duchi.lab` -> Registro `A` (Acceso Remoto SSH)

### Validación de Sintaxis y Arranque
```bash
named-checkconf
named-checkzone gualan-duchi.lab /var/named/gualan-duchi.lab.zone
chown root:named /var/named/gualan-duchi.lab.zone
systemctl enable --now named
```

## 03. Aseguramiento Seguridad SELinux / Firewall
* **Firewalld:**
  ```bash
  firewall-cmd --permanent --add-service=dns
  firewall-cmd --reload
  ```
* **SELinux:** Se restauraron los contextos de seguridad de los archivos de zona (`restorecon -Rv /var/named/`) para garantizar la etiqueta `named_zone_t`.

## 04. Pruebas de Aceptación y Troubleshooting
* **Validación desde Cliente:** Se configuró la IP del servidor CentOS como DNS primario en el cliente Windows y se verificó la resolución directa mediante `nslookup`:
  ```cmd
  nslookup web.gualan-duchi.lab
  nslookup ssh.gualan-duchi.lab
  ```

> **[AQUÍ VA LA IMAGEN 8 (OPCIONAL): Captura de la prueba `nslookup` desde Windows o CentOS]**

* **Incidente Resuelto:** Al ejecutar inicialmente `dnf install -y bind bind-utils` como usuario estándar `sgualan`, el sistema bloqueó la operación por falta de privilegios. Se corrigió anteponiendo `sudo` al comando.