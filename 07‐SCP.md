### PÁGINA 6: `04-Transferencia-SCP`
*(Crea una nueva página llamada `04-Transferencia-SCP` y pega todo este bloque)*

```markdown
# 04 - Transferencia de Archivos por SCP (1.0 pt)

**IMPORTANTE:** Los comandos `scp` se ejecutan **desde la terminal de tu PC anfitriona (Cliente)**, NO dentro de Ubuntu.

## 1. Preparar un archivo en Ubuntu (para luego descargarlo)
En la terminal de **Ubuntu Server**:
```bash
echo "Archivo creado en el servidor Ubuntu" > ~/archivo_servidor.txt

### 2. Comandos a Ejecutar en tu PC Anfitriona (Cliente)
*Abre CMD / PowerShell (Windows) o Terminal (Linux) en tu PC anfitriona:*


# 1. Crear un archivo de prueba en tu PC anfitriona
echo "Archivo enviado desde el cliente" > archivo_cliente.txt

# 2. SUBIDA (Cliente -> Servidor): Enviar archivo hacia /home/tu_usuario en Ubuntu
scp -P 2222 archivo_cliente.txt tu_usuario@IP_DE_UBUNTU:/home/tu_usuario/

# 3. BAJADA (Servidor -> Cliente): Descargar archivo desde Ubuntu hacia tu carpeta actual (.)
scp -P 2222 tu_usuario@IP_DE_UBUNTU:/home/tu_usuario/archivo_servidor.txt .

# 4. Verificar que el archivo descargado está en tu PC (TOMAR CAPTURA 7)
ls -l archivo_servidor.txt



*(En Ubuntu puedes ejecutar `ls -l ~` para confirmar que también llegó `archivo_cliente.txt`).*

## Qué puede salir bien vs. Qué puede salir mal

### Lo que debe salir bien (Verificación)
* En la consola del cliente aparecerá el nombre del archivo seguido de `100%` y la velocidad de transferencia para ambos comandos.

### Qué puede salir mal y cómo arreglarlo
* **Error:** `ssh: connect to host ... port 22: Connection refused` o `scp: illegal option -- p`
  * *Causa:* Usaste `-p` minúscula en lugar de `-P` mayúscula.
  * *Solución:* En `scp`, el puerto siempre lleva `-P` mayúscula: `scp -P 2222 ...`.

* **Error:** `scp: /home/usuario/archivo_cliente.txt: Permission denied`
  * *Causa:* Intentaste enviar el archivo a una carpeta de otro usuario o a `/` donde no tienes permisos.
  * *Solución:* Asegúrate de escribir exactamente la ruta de tu propio usuario: `tu_usuario@IP_DE_UBUNTU:/home/tu_usuario/`.