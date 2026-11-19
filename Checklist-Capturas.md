## 📄 PÁGINA 5: `03-Servidor-SSH.md`

```markdown
# 🔐 03 - Servidor SSH en Puerto Personalizado (1.0 pt)

### Qué debes cumplir y en qué fijarte
1. Hacer **respaldo (`.bak`)** de `/etc/ssh/sshd_config` antes de modificarlo[cite: 1].
2. Cambiar el puerto por defecto (`22`) a uno personalizado (usaremos **`2222`**)[cite: 1].
3. Autorizar el puerto `2222` tanto en **SELinux** como en el **Firewall** (si olvidas uno, no conectará).
4. Conectarte **desde fuera** (desde la terminal de tu PC anfitriona) usando la IP de CentOS y el puerto `2222`[cite: 1].

### Códigos a ejecutar en CentOS
```bash
# 1. Instalar servidor SSH (por si no está instalado)
sudo dnf install openssh-server -y

# 2. OBLIGATORIO: Respaldar archivo de configuración y comprobar respaldo
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
ls -l /etc/ssh/sshd_config*

# 3. Editar configuración de SSH
sudo nano /etc/ssh/sshd_config