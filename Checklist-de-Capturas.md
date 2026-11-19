## 📄 PÁGINA 4: `02-Estructura-Archivos.md`

```markdown
# 📂 02 - Estructura del Sistema de Archivos (1.0 pt)

### Qué debes cumplir y en qué fijarte
1. Mostrar en terminal la jerarquía de directorios partiendo desde la raíz `/` usando `tree` con un nivel limitado para que sea legible[cite: 1].
2. Tener a mano la función de cada directorio mostrado para explicarlo luego en tu informe (si solo muestras el árbol sin explicarlo, te ponen 0.5 en lugar de 1.0)[cite: 1].

### Códigos a ejecutar en CentOS
```bash
# 1. Instalar el paquete tree
sudo dnf install tree -y

# 2. Mostrar estructura de directorios desde la raíz (TOMAR CAPTURA 3)
tree -L 1 /