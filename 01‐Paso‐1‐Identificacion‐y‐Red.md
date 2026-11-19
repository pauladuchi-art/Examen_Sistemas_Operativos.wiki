# 🌐 01 - Identificación del Servidor y Conectividad (1.0 pt)

### Qué debes cumplir y en qué fijarte
1. Iniciar sesión con tu **usuario personal** (no uses la cuenta por defecto ni `localhost`)[cite: 1].
2. Cambiar el nombre del equipo (*hostname*) a uno identificable con tu apellido[cite: 1].
3. Averiguar qué dirección IP te dio el router (la necesitarás en todos los pasos siguientes).
4. Enviar **exactamente 10 paquetes** `ping` hacia Internet y verificar `0% packet loss`[cite: 1].

### Códigos a ejecutar en CentOS
```bash
# 1. Cambiar el nombre del equipo (usa tu apellido)
sudo hostnamectl set-hostname srv-apellido

# 2. Actualizar la terminal para ver el nuevo nombre en el prompt
exec bash

# 3. Verificar usuario y nombre de equipo (TOMAR CAPTURA 1)
whoami
hostname
hostnamectl

# 4. Ver la dirección IP de la máquina virtual (anótala)
ip a

# 5. Prueba de conectividad con 10 paquetes hacia Internet (TOMAR CAPTURA 2)
ping -c 10 8.8.8.8