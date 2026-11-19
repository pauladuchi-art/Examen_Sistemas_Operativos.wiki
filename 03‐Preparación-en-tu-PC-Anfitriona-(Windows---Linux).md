### PÁGINA 3: `01-Identificacion-y-Conectividad`

*Ten instalado FileZilla Client listo para abrir.*

*Si tu anfitrión es Windows, verifica en Configuración > Red e Internet que tu red actual esté marcada como Perfil Privado para evitar que el Firewall de Windows bloquee tus conexiones salientes hacia Ubuntu.*

*(Crea una nueva página llamada `01-Identificacion-y-Conectividad` y pega todo este bloque)*

```markdown
# 01 - Identificación del Servidor y Conectividad (1.0 pt)

Inicia sesión en Ubuntu Server con tu usuario personal (no como `root`).

## Comandos a Ejecutar
```bash
# 1. Actualizar repositorios del sistema (recomendado al iniciar)
sudo apt update

# 2. Cambiar el nombre del equipo por uno personalizado con tu apellido (0.5 pts)
sudo hostnamectl set-hostname srv-apellido

# 3. Recargar la terminal para ver el nuevo nombre en el prompt
exec bash

# 4. Evidenciar usuario y nombre de equipo (TOMAR CAPTURA 1)
whoami
hostname
hostnamectl

# 5. Consultar la dirección IP asignada a tu servidor Ubuntu (anótala)
ip a

# 6. Prueba de conectividad a Internet enviando exactamente 10 paquetes (0.5 pts - TOMAR CAPTURA 2)
ping -c 10 8.8.8.8