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

### PÁGINA 4: `02-Estructura-de-Archivos`
*(Crea una nueva página llamada `02-Estructura-de-Archivos` y pega todo este bloque)*

```markdown
# 02 - Estructura del Sistema de Archivos (1.0 pt)

## Comandos a Ejecutar
```bash
# 1. Instalar la herramienta tree
sudo apt install tree -y

# 2. Mostrar la estructura de directorios desde la raíz / en 1 nivel (TOMAR CAPTURA 3)
tree -L 1 /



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