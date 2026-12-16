# 📦 Repositorio APT oficial de Soplos Linux Sway

Repositorio APT oficial de Soplos Linux Sway

## 🛠️ Instalación

### ⚡ Con un solo comando
```bash
curl -fsSL https://raw.githubusercontent.com/SoplosLinux/sway/main/install.sh | sudo bash
```

### 🔧 A mano

#### 1️⃣ Añadir la clave GPG
```bash
# Descargar e instalar la clave GPG
sudo mkdir -p /usr/share/keyrings
wget -qO - https://raw.githubusercontent.com/SoplosLinux/sway/main/public.key | sudo gpg --dearmor -o /usr/share/keyrings/sway.gpg
```

#### 2️⃣ Añadir el repositorio
Crea el fichero `/etc/apt/sources.list.d/sway.sources` (formato deb822, el mismo que usa Soplos Repo Selector):

```
Types: deb
URIs: https://raw.githubusercontent.com/SoplosLinux/sway/main/
Suites: stable
Components: main
Signed-By: /usr/share/keyrings/sway.gpg
```

```bash
# Actualizar índices
sudo apt update
```

### 3️⃣ Instalar paquetes

```bash
sudo apt install nombre-del-paquete
```

## 🔍 Buscar paquetes disponibles
Para ver todos los paquetes disponibles:

```bash
apt search soplos
```

## 🔗 Links útiles

- [🌐 Sitio web](https://soploslinux.com/)
- [💬 Foro](https://soploslinux.com/foros)
- [📱 Telegram](https://t.me/+GnlviUOh1rdhM2M0)

## 🤝 Contribuir
¿Encontraste un error o tienes una sugerencia? ¡Abre un issue!

## 📝 Licencia
Este repositorio está bajo la licencia GPL-3.0.
