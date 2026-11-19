### PÁGINA 7: `05-Servidor-Apache`
*(Crea una nueva página llamada `05-Servidor-Apache` y pega todo este bloque)*

```markdown
# 05 - Servidor Web Apache2 (2.0 pts)

## Comandos a Ejecutar en Ubuntu Server
```bash
# 1. Instalar el servidor web Apache2
sudo apt install apache2 -y

# 2. OBLIGATORIO POR RÚBRICA: Respaldar archivo de configuración principal y el index.html
sudo cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf.bak
sudo cp /var/www/html/index.html /var/www/html/index.html.bak

# 3. Verificar que existen los respaldos (TOMAR CAPTURA 8)
ls -l /etc/apache2/apache2.conf* /var/www/html/index.html*

# 4. Permitir tráfico HTTP en el Firewall
sudo ufw allow 'Apache'
sudo ufw reload

# 5. Habilitar e iniciar el servicio Apache2
sudo systemctl enable apache2
sudo systemctl start apache2

# 6. Editar index.html SIN BORRAR su contenido (Regla clave de la rúbrica - TOMAR CAPTURA 9)
sudo nano /var/www/html/index.html

Dentro de `nano` (MUY IMPORTANTE)[cite: 7]:

* **NO borres el código HTML existente** (la rúbrica te quita 0.5 puntos si borras todo el archivo)[cite: 7].
* Baja con las flechas hasta encontrar la etiqueta `<body>` o el primer título `It works!` (cerca de la línea 200, o usa `Ctrl + W` y busca `It works!`)[cite: 7].
* Justo debajo de ese título, agrega esta línea con tu nombre y apellido[cite: 7]:

```html
<h1 style="color: red; text-align: center;">Servidor Apache configurado por: nombre_apellido</h1>
```

* Guarda con `Ctrl + O`, pulsa `Enter` y sal con `Ctrl + X`[cite: 7].

## Comprobación en tu PC Anfitriona

1. Abre Chrome, Edge o Firefox en tu PC anfitriona[cite: 7].
2. En la barra de direcciones escribe: `http://IP_DE_UBUNTU`[cite: 7]
3. Toma la **CAPTURA 10** donde se vea la URL con la IP, la página por defecto de Apache2 Ubuntu y tu `nombre_apellido` en rojo[cite: 7].

## Qué puede salir bien vs. Qué puede salir mal

### Lo que debe salir bien (Verificación)
* El navegador carga la página **"Apache2 Default Page"** junto con tu encabezado personal en rojo[cite: 8].

### Qué puede salir mal y cómo arreglarlo
* **Error: El navegador dice "No se puede acceder a este sitio" o se queda cargando**[cite: 8]
  * *Causa 1:* El navegador autocorrigió a `https://` (puerto 443 cerrado)[cite: 8].
  * *Solución 1:* Borra la barra de direcciones y escribe explícitamente `http://192.168.X.X`[cite: 8].
  * *Causa 2:* Apache2 está detenido[cite: 8].
  * *Solución 2:* Ejecuta `sudo systemctl restart apache2 && sudo systemctl status apache2`[cite: 8].

* **Error: La página carga pero no se ve tu `nombre_apellido`**[cite: 8]
  * *Causa:* Caché del navegador o guardaste en otro archivo[cite: 8].
  * *Solución:* Pulsa `Ctrl + F5` en el navegador para recargar sin caché y verifica con `grep -i "nombre_apellido" /var/www/html/index.html` que el texto sí esté guardado[cite: 8].