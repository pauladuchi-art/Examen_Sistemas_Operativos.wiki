### PÁGINA 9: `07-Posibles-Errores-y-Soluciones`
*(Crea una nueva página llamada `07-Posibles-Errores-y-Soluciones` y pega todo este bloque)*

```markdown
# 07 - Guía de Emergencia: Posibles Errores y Soluciones Rápidas

Si algo falla durante los 45 minutos del examen, busca el síntoma exacto aquí:

| Servicio | Síntoma / Mensaje de Error | Causa Probable | Solución Inmediata |
| :--- | :--- | :--- | :--- |
| **Red / VM** | `ping` o `ssh` desde mi PC dicen `Tiempo de espera agotado` | La VM sigue en modo NAT o el router cambió la IP | Cambia la red de la VM a **Adaptador Puente** y revisa la IP actual en Ubuntu con `ip a`. |
| **APT** | `E: Unable to locate package ...` | Lista de paquetes desactualizada | Ejecuta `sudo apt update` antes de volver a ejecutar `sudo apt install ...`. |
| **SSH** | Cambié el puerto a `2222` en `sshd_config` pero sigue entrando solo por el `22` | `ssh.socket` de Ubuntu sobreescribe el puerto | Ejecuta:<br>`sudo systemctl disable --now ssh.socket`<br>`sudo systemctl enable --now ssh.service`<br>`sudo systemctl restart ssh` |
| **SSH** | `Job for ssh.service failed` al reiniciar | Error de escritura en `/etc/ssh/sshd_config` | Ejecuta `sudo sshd -t` para ver en qué línea está el error. Si lo dañaste, restaura con `sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config`. |
| **SCP** | `ssh: connect to host ... port 22: Connection refused` | Usaste `-p` minúscula en `scp` | En `scp` el puerto lleva **`-P` mayúscula**: `scp -P 2222 archivo usuario@IP:/home/usuario/`. |
| **Apache** | El navegador dice `No se puede acceder a este sitio` | El navegador puso `https://` o UFW bloquea el puerto 80 | Escribe **`http://IP_DE_UBUNTU`** (sin la `s`) y ejecuta `sudo ufw allow 80/tcp`. |
| **FTP** | `500 OOPS: refusing to run with writable root inside chroot()` | Falta directiva de escritura en chroot | Ejecuta `echo "allow_writeable_chroot=YES" | sudo tee -a /etc/vsftpd.conf` y luego `sudo systemctl restart vsftpd`. |
| **FTP** | FileZilla se queda congelado en `LIST` / `MLSD` | Firewall bloqueando modo pasivo | En FileZilla ve a **Edición > Opciones > FTP** y cambia el modo de transferencia a **Activo**. |
| **Firewall** | Ningún servicio conecta desde tu PC anfitriona | UFW está bloqueando los puertos | Abre los puertos directamente:<br>`sudo ufw allow 2222/tcp`<br>`sudo ufw allow 80/tcp`<br>`sudo ufw allow 21/tcp`<br>`sudo ufw reload` |