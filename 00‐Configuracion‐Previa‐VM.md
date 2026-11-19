# 00 - Configuración Previa de la Máquina Virtual (Antes de Encender)

Realiza estas configuraciones en VirtualBox o VMware mientras tu máquina virtual **Ubuntu Server** está **APAGADA**.

## 1. Configuración de Red (Paso Obligatorio)
1. Abre la configuración de tu VM $\rightarrow$ **Red** $\rightarrow$ **Adaptador 1**.
2. Cambia el modo de red de `NAT` a:
   * **VirtualBox:** `Adaptador puente` (Bridged Adapter) y selecciona tu tarjeta Wi-Fi o Ethernet activa.
   * **VMware:** `Bridged` (Connected directly to the physical network).
* **Por qué se hace:** En modo NAT, tu PC anfitriona no puede conectarse hacia Ubuntu por SSH, SCP ni FileZilla. En modo Puente, tu router asigna una IP local real a Ubuntu para que ambas máquinas se vean y tengan salida a Internet.

## 2. Verificación del Entorno sin GUI (+2 Puntos Extra)
* Asegúrate de estar usando **Ubuntu Server** (solo terminal, sin entorno de escritorio).
* Si por error instalaste Ubuntu Desktop con interfaz gráfica, puedes desactivar la interfaz gráfica antes de empezar ejecutando en terminal:
```bash
sudo systemctl set-default multi-user.target
sudo reboot