# ⚙️ Paso 0: Configuración Previa de la Máquina Virtual (Antes de encender)

Para que tu PC anfitriona (Windows/Linux) pueda conectarse por **SSH, SCP y FileZilla** hacia CentOS, y al mismo tiempo CentOS tenga salida a Internet, debes configurar la red correctamente antes de iniciar.

### 1. Configuración de Red en VirtualBox / VMware
1. Selecciona tu máquina virtual CentOS (apagada) y entra a **Configuración > Red**.
2. En **Adaptador 1**, cambia *NAT* por:
   * **VirtualBox:** `Adaptador puente` (Bridged Adapter) -> Selecciona tu tarjeta Wi-Fi o Ethernet activa.
   * **VMware:** `Bridged` (Connected directly to the physical network).
   *(¿Por qué? Porque en modo NAT tu PC anfitriona no puede ver la IP de la VM fácilmente. En modo Puente, tu router le da una IP real de tu casa/red local a CentOS, permitiendo que se vean entre sí y salgan a Internet).*

### 2. Recomendaciones antes de arrancar
* **RAM:** Mínimo 1024 MB (1 GB) o 2048 MB (2 GB).
* **Instalación sin GUI (Para +2 puntos extra):** Si vas a instalar CentOS desde cero, en *Software Selection* elige **Minimal Install**. Durante la instalación crea tu usuario personal (ej. `jperez`) y márcalo como administrador.
* **Desactivar Firewall de Windows (Temporalmente):** Si usas Windows como anfitrión, asegúrate de que tu red esté en perfil **Privado** para que no bloquee la salida hacia FileZilla o SSH.