# 03 - Acceso Remoto SSH y Transferencia SCP

## 01. Arquitectura y Requisitos
* **Rol del Servicio:** Administración remota segura del servidor y transferencia bidireccional de archivos mediante puerto no estándar.
* **Paquete Instalado:** `openssh-server` (`sshd`)
* **Puerto Personalizado:** `2222/TCP` (en reemplazo del puerto 22 por defecto)
* **Usuario de Prueba:** `alumno`
* **Archivos Clave y Respaldos:**
  * Configuración: `/etc/ssh/sshd_config`
  * Respaldo: `/root/backups_interciclo/sshd_config.bak_...`

## 02. Despliegue y Configuración

### Respaldo y Cambio de Puerto
```bash
cp -p /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak_$(date +%d%m%Y_%H%M%S)
# Edición de Port 2222 en /etc/ssh/sshd_config
systemctl restart sshd
systemctl status sshd --no-pager
```

> **[AQUÍ VA LA IMAGEN 14: Captura de `systemctl status sshd` escuchando en el puerto 2222]**

## 03. Aseguramiento Seguridad SELinux / Firewall
* **SELinux (Gestión de Puerto Personalizado):**
  ```bash
  semanage port -a -t ssh_port_t -p tcp 2222
  ```
* **Firewalld:**
  ```bash
  firewall-cmd --permanent --add-port=2222/tcp
  firewall-cmd --reload
  ```

## 04. Pruebas de Aceptación y Troubleshooting

### 1. Conexión Remota SSH desde Cliente Windows
```cmd
ssh -p 2222 alumno@ssh.gualan-duchi.lab
```

> **[AQUÍ VA LA IMAGEN 15: Captura de la consola Windows conectándose por `ssh -p 2222` hacia `srv-gualan-duchi`]**

### 2. Transferencia Bidireccional SCP (Subida y Descarga)
```cmd
:: Subida (Cliente -> Servidor)
scp -P 2222 subida_cliente.txt alumno@ssh.gualan-duchi.lab:/home/alumno/

:: Descarga (Servidor -> Cliente)
scp -P 2222 alumno@ssh.gualan-duchi.lab:/home/alumno/descarga_servidor.txt .
type descarga_servidor.txt
```

> **[AQUÍ VA LA IMAGEN 16: Captura de la consola Windows ejecutando ambos comandos `scp -P 2222` al 100% y `type descarga_servidor.txt`]**
> **[AQUÍ VA LA IMAGEN 17: Captura del servidor CentOS verificando con `ls -la /home/alumno/` y `cat` el archivo recibido]**

* **Incidentes Resueltos:**
  1. **Diferencia de sintaxis entre SSH y SCP:** El parámetro de puerto en `scp` requiere `-P` en mayúscula (a diferencia de `-p` minúscula en `ssh`), además de asignar propiedad (`chown alumno:alumno`) a los archivos creados por `root` en `/home/alumno/` para permitir su descarga.
  2. **Comandos en consola cliente:** Al intentar listar en Windows CMD con `ls -la`, se sustituyó por el comando nativo `type descarga_servidor.txt` para validar el contenido recibido.