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