### PÁGINA 5: `03-Servidor-SSH`
*(Crea una nueva página llamada `03-Servidor-SSH` y pega todo este bloque)*

```markdown
# 03 - Servidor SSH en Puerto Personalizado (1.0 pt)

## Comandos a Ejecutar en Ubuntu Server
```bash
# 1. Instalar el servidor OpenSSH
sudo apt install openssh-server -y

# 2. OBLIGATORIO POR RÚBRICA: Respaldar archivo de configuración original
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# 3. Verificar que existe el respaldo (TOMAR CAPTURA 4)
ls -l /etc/ssh/sshd_config*

# 4. Editar el archivo de configuración de SSH
sudo nano /etc/ssh/sshd_config

## Qué puede salir bien vs. Qué puede salir mal

### Lo que debe salir bien (Verificación)
* El prompt de tu terminal ahora debe verse como `tu_usuario@srv-apellido:~$`.
* Al ejecutar `ip a`, en tu interfaz de red (`enp0s3` o `ens33`) debe aparecer una línea `inet 192.168.X.X/24`.
* Al finalizar `ping -c 10 8.8.8.8`, la penúltima línea debe decir exactamente: `10 packets transmitted, 10 received, 0% packet loss`.

### Qué puede salir mal y cómo arreglarlo
* **Error:** `ping: connect: Network is unreachable` o `100% packet loss`
  * *Causa:* La tarjeta de red está apagada o no recibió IP en modo Puente.
  * *Solución:* Fuerza la obtención de IP por DHCP ejecutando:
    ```bash
    sudo dhclient -v
    ```
    Si sigue sin dar IP, apaga la VM, revisa en VirtualBox/VMware que en **Adaptador Puente** hayas elegido la tarjeta correcta (ej. Wi-Fi si usas Wi-Fi, o Ethernet si usas cable) y vuelve a encender.

* **Error:** `Temporary failure in name resolution` al hacer ping a un dominio
  * *Causa:* Falla de DNS.
  * *Solución:* Haz el ping directamente a la IP pública de Google (`ping -c 10 8.8.8.8`) que no requiere DNS, o asigna DNS temporal con `echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf`.

---

## Qué puede salir bien vs. Qué puede salir mal

### Lo que debe salir bien (Verificación)
* Se despliega un árbol limpio desde `/` mostrando los directorios principales (`bin`, `boot`, `dev`, `etc`, `home`, `lib`, `media`, `mnt`, `opt`, `proc`, `root`, `run`, `sbin`, `srv`, `sys`, `tmp`, `usr`, `var`) sin salirse de la pantalla.

### Qué puede salir mal y cómo arreglarlo
* **Error:** `Command 'tree' not found` o falla `apt install tree`
  * *Causa:* No actualizaste repositorios antes.
  * *Solución:* Ejecuta `sudo apt update && sudo apt install tree -y`.

* **Problema visual:** Si usas `tree -L 2 /`, salen cientos de líneas y no cabe en la captura
  * *Solución:* Usa `tree -L 1 /` para la captura general de toda la raíz, o si quieres mostrar 2 niveles solo de directorios usa `tree -d -L 2 /`.

## Apuntes para Explicar en el Informe (Obligatorio para el 1.0 pt)
* `/`: Directorio raíz, origen de toda la jerarquía de archivos en Linux.
* `/bin` y `/usr/bin`: Binarios y comandos ejecutables esenciales para todos los usuarios (`ls`, `cp`, `ping`).
* `/sbin` y `/usr/sbin`: Binarios de administración del sistema reservados para `root`.
* `/boot`: Archivos necesarios para el arranque del sistema (Kernel de Linux y gestor GRUB).
* `/dev`: Archivos especiales que representan los dispositivos de hardware.
* `/etc`: Archivos de configuración global del sistema y servicios (SSH, Apache, FTP).
* `/home`: Directorios personales de cada usuario estándar.
* `/root`: Directorio personal del superusuario administrador (`root`).
* `/lib` y `/lib64`: Librerías compartidas necesarias para ejecutar programas del sistema.
* `/media` y `/mnt`: Puntos de montaje temporales para dispositivos externos o particiones.
* `/opt`: Software adicional o de terceros.
* `/proc` y `/sys`: Sistemas de archivos virtuales en RAM con información en tiempo real del kernel y procesos.
* `/run`: Datos temporales de procesos en ejecución desde el último arranque.
* `/srv`: Datos específicos de servicios alojados en el servidor.
* `/tmp`: Archivos temporales del sistema y usuarios.
* `/usr`: Aplicaciones, utilidades y librerías de uso general.
* `/var`: Archivos variables como registros del sistema (`/var/log`) y sitios web (`/var/www`).

---

Dentro de `nano`:

1. Busca la línea `#Port 22` (usa `Ctrl + W`, escribe `Port` y pulsa `Enter`).
2. Borra el símbolo `#` y cambia `22` por `2222`, quedando así:

```plaintext
Port 2222
```

3. Guarda con `Ctrl + O`, pulsa `Enter` y sal con `Ctrl + X`.

```bash
# 5. Configurar el Firewall (UFW) en Ubuntu para permitir el puerto 2222
sudo ufw allow 2222/tcp
sudo ufw reload

# 6. Reiniciar y verificar el estado del servicio SSH (TOMAR CAPTURA 5)
sudo systemctl enable ssh
sudo systemctl restart ssh
sudo systemctl status ssh
```

## Comandos a Ejecutar en tu PC Anfitriona (Cliente)

Abre **CMD / PowerShell** (en Windows) o **Terminal** (en Linux) en tu PC anfitriona:

```bash
# Conectarse al servidor Ubuntu usando el puerto personalizado 2222 (TOMAR CAPTURA 6)
ssh -p 2222 tu_usuario@IP_DE_UBUNTU
```

*(Escribe `yes`, presiona Enter e ingresa tu contraseña. Cuando entres, verás `tu_usuario@srv-apellido`. Escribe `exit` para cerrar la sesión SSH y volver a tu PC anfitriona).*

## Qué puede salir bien vs. Qué puede salir mal

### Lo que debe salir bien (Verificación)
* `systemctl status ssh` debe mostrar `active (running)` en verde y en las últimas líneas decir `Server listening on 0.0.0.0 port 2222`.
* Desde la PC anfitriona, `ssh -p 2222` pide contraseña y te da acceso a la consola de Ubuntu.

### Qué puede salir mal y cómo arreglarlo
* **Error en Ubuntu 22.04 / 24.04: Cambiaste `Port 2222` en `sshd_config`, reiniciaste, pero sigue escuchando en el puerto `22`**
  * *Causa:* Las versiones recientes de Ubuntu Server usan `ssh.socket` por systemd, que ignora el puerto de `sshd_config` hasta desactivar el socket.
  * *Solución:* Ejecuta estos 3 comandos para que obedezca tu `sshd_config`:
    ```bash
    sudo systemctl disable --now ssh.socket
    sudo systemctl enable --now ssh.service
    sudo systemctl restart ssh
    ```

* **Error en el cliente:** `ssh: connect to host 192.168.X.X port 2222: Connection refused`
  * *Causa:* El servicio SSH está detenido o no se aplicó el cambio de puerto.
  * *Solución:* Revisa que no haya errores de escritura en `/etc/ssh/sshd_config` ejecutando `sudo sshd -t` (si no devuelve nada, la sintaxis está perfecta).