### PÁGINA 8: `06-Servidor-FTP`
*(Crea una nueva página llamada `06-Servidor-FTP` y pega todo este bloque)*

```markdown
# 06 - Servidor FTP (vsftpd) y FileZilla (2.0 pts)

## Comandos a Ejecutar en Ubuntu Server
```bash
# 1. Instalar el servidor FTP vsftpd
sudo apt install vsftpd -y

# 2. OBLIGATORIO POR RÚBRICA: Respaldar archivo de configuración original
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak

# 3. Verificar que existe el respaldo (TOMAR CAPTURA 11)
ls -l /etc/vsftpd.conf*

# 4. Editar la configuración de vsftpd
sudo nano /etc/vsftpd.conf

Dentro de `nano`[cite: 9]:

1. Busca y asegúrate de que estas líneas queden descomentadas (sin `#`) y con estos valores exactos[cite: 9]:

```plaintext
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
```

2. Baja hasta el final del archivo (`Alt + /`) y agrega esta línea obligatoria para permitir subir archivos dentro de la carpeta personal[cite: 9]:

```plaintext
allow_writeable_chroot=YES
```

3. Guarda con `Ctrl + O`, pulsa `Enter` y sal con `Ctrl + X`[cite: 9].

```bash
# 5. Abrir puerto 21 (FTP) y puertos pasivos en el Firewall
sudo ufw allow 21/tcp
sudo ufw allow 40000:50000/tcp
sudo ufw reload

# 6. Reiniciar y verificar el servicio vsftpd (TOMAR CAPTURA 12)
sudo systemctl enable vsftpd
sudo systemctl restart vsftpd
sudo systemctl status vsftpd
```

## Comprobación en FileZilla (PC Anfitriona)

1. Abre **FileZilla Client** en tu PC anfitriona[cite: 10].
2. Rellena los campos superiores de **Conexión rápida**[cite: 10]:
   * **Servidor:** `IP_DE_UBUNTU`[cite: 10]
   * **Nombre de usuario:** `tu_usuario` *(tu usuario de Ubuntu)*[cite: 10]
   * **Contraseña:** `tu_contraseña`[cite: 10]
   * **Puerto:** `21`[cite: 10]
3. Haz clic en **Conexión rápida** (si sale ventana de certificado TLS, pulsa *Aceptar*)[cite: 10].
4. **Prueba de subida:** En el panel izquierdo (Sitio local - tu PC), haz clic derecho sobre cualquier archivo pequeño y pulsa **Subir** (o arrástralo al panel derecho)[cite: 10].
5. **Prueba de descarga:** En el panel derecho (Sitio remoto - Ubuntu), haz clic derecho sobre un archivo (ej. `archivo_servidor.txt`) y pulsa **Descargar** (o arrástralo al panel izquierdo)[cite: 10, 11].
6. Toma la **CAPTURA 13** donde se vea: los datos de conexión arriba, el mensaje `Directorio listado correctamente` y los archivos transferidos en ambos paneles[cite: 11].

## Qué puede salir bien vs. Qué puede salir mal

### Lo que debe salir bien (Verificación)
* En el registro superior de FileZilla aparecen en verde `Transferencia de archivo exitosa` tanto para la subida como para la descarga[cite: 11].

### Qué puede salir mal y cómo arreglarlo
* **Error en FileZilla:** `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`[cite: 11]
  * *Causa:* Faltó agregar `allow_writeable_chroot=YES` o quedó con un espacio/error tipográfico[cite: 11].
  * *Solución:* Ejecuta `echo "allow_writeable_chroot=YES" | sudo tee -a /etc/vsftpd.conf && sudo systemctl restart vsftpd`[cite: 11].

* **Error en FileZilla:** `530 Login incorrect`[cite: 11]
  * *Causa:* El shell de tu usuario no está listado o escribiste mal usuario/contraseña[cite: 11].
  * *Solución:* Verifica que `/bin/bash` esté en `/etc/shells` ejecutando `grep bash /etc/shells`. Si no sale, añádelo con `echo "/bin/bash" | sudo tee -a /etc/shells`[cite: 11].

* **Error en FileZilla: Conecta (`230 Login successful`), pero se queda congelado en `MLSD` o `LIST` y da `Error al recuperar el listado del directorio`**[cite: 12]
  * *Causa:* El firewall de Windows bloquea el modo pasivo de FTP[cite: 12].
  * *Solución rápida en FileZilla:* Ve al menú superior **Edición - Opciones - Conexión - FTP**, selecciona **Activo** en lugar de Pasivo, pulsa *Aceptar* y vuelve a conectar[cite: 12].
