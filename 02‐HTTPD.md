# 02 - Servidor Web (Apache / httpd)

## 01. Arquitectura y Requisitos
* **Rol del Servicio:** Alojamiento de la portada de identificación del grupo y de la interfaz de inicio de sesión clonada (estilo Netflix) desplegada con fines estrictamente académicos en entorno aislado de laboratorio (`http://web.gualan-duchi.lab`).
* **Paquete Instalado:** `httpd` (Apache 2.4)
* **Puerto Utilizado:** `80/TCP` (HTTP)
* **Archivos Clave y Respaldos:**
  * Configuración principal: `/etc/httpd/conf/httpd.conf`
  * Portada de integrantes y logos: `/var/www/html/index.html`
  * Réplica académica de Login (estilo Netflix): `/var/www/html/login.html`
  * Respaldos en `/root/backups_interciclo/`: `httpd.conf.bak_...`, `welcome.conf.bak_...` e `index.html.bak_...`

## 02. Despliegue y Configuración

### Instalación y Respaldos Previos
```bash
dnf install -y httpd
cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.bak_$(date +%d%m%Y_%H%M%S)
cp -p /etc/httpd/conf.d/welcome.conf /root/backups_interciclo/welcome.conf.bak_$(date +%d%m%Y_%H%M%S)
[ -f /var/www/html/index.html ] && cp -p /var/www/html/index.html /root/backups_interciclo/index.html.bak_$(date +%d%m%Y_%H%M%S)
```

<img width="975" height="344" alt="image" src="https://github.com/user-attachments/assets/e6fe5a8e-98c1-4500-8f00-30b5d49692d1" />

<img width="975" height="196" alt="image" src="https://github.com/user-attachments/assets/94f8abe5-c9bd-435b-b22f-8351523ad1ab" />


### Personalización Web (Integrantes + Clon Académico Estilo Netflix)
1. **Portada de Identificación (`/var/www/html/index.html`):** Muestra el entorno de laboratorio, los logos institucionales, los nombres de las integrantes (`1. Siorely_gualan` y `2. Paula_duchi`) y el acceso hacia la práctica de clonación visual.
2. **Clon de Inicio de Sesión (`/var/www/html/login.html`):** Interfaz maquetada con fines 100% académicos replicando el formulario de acceso estilo Netflix (fondo oscuro, tarjeta translúcida, campos de correo/contraseña y aviso explícito de laboratorio académico), servida localmente desde Apache sin conexión ni captura de datos reales.

<img width="975" height="617" alt="image" src="https://github.com/user-attachments/assets/fc3c9d60-c50b-4c33-9123-a8a1572c20ff" />

### Permisos y Habilitación del Servicio
```bash
chown -R apache:apache /var/www/html/
chmod -R 644 /var/www/html/*.html
systemctl enable --now httpd
systemctl status httpd --no-pager
```

## 03. Aseguramiento Seguridad SELinux / Firewall
* **Firewalld:**
  ```bash
  firewall-cmd --permanent --add-service=http
  firewall-cmd --reload
  ```
* **SELinux:** Se aplicó `restorecon -Rv /var/www/html/` para asignar el contexto `httpd_sys_content_t` a `index.html` y `login.html`, evitando bloqueos de lectura (Error 403 Forbidden) bajo modo `Enforcing`.

<img width="975" height="617" alt="image" src="https://github.com/user-attachments/assets/f85d5943-b880-436a-b979-fc696dbeeba6" />

## 04. Pruebas de Aceptación y Troubleshooting
* **Prueba en Navegador Cliente:** Se accedió desde el equipo anfitrión Windows a `http://web.gualan-duchi.lab`, verificando la carga de la portada con los datos de `Siorely_gualan` y `Paula_duchi`, y la visualización de la interfaz clonada de inicio de sesión estilo Netflix.

<img width="975" height="1033" alt="image" src="https://github.com/user-attachments/assets/ceb59bf3-3546-4e17-8b9f-6e8d21c80adb" />

<img width="1600" height="861" alt="image" src="https://github.com/user-attachments/assets/7815a6db-f081-41b7-8c16-91ac77bf2788" />


* **Incidente Resuelto:** Al ejecutar `firewall-cmd --permanent --add-service=http`, el sistema mostró `Warning: ALREADY_ENABLED: http`. Se verificó con `firewall-cmd --list-all` que el servicio ya estaba activo y se aseguró mediante `chmod 644` y `restorecon -Rv /var/www/html/` que los archivos HTML tuvieran permisos de lectura para `apache`.