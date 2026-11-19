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