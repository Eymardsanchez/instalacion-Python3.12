#!/bin/bash

# Terminar el script inmediatamente si ocurre un error
set -e

echo "=== 1. Actualizando sistema e instalando dependencias ==="
sudo apt update && sudo apt upgrade -y
sudo apt install -y wget build-essential zlib1g-dev libssl-dev libncurses5-dev \
libnss3-dev libreadline-dev libffi-dev libsqlite3-dev libbz2-dev libgdbm-dev \
liblzma-dev tk-dev

echo "=== 2. Descargando código fuente de Python 3.12.2 ==="
wget https://python.org

echo "=== 3. Extrayendo archivos ==="
tar -xf Python-3.12.2.tgz
cd Python-3.12.2

echo "=== 4. Configurando y optimizando (Esto puede tardar unos minutos) ==="
./configure --enable-optimizations

echo "=== 5. Compilando Python ==="
make -j$(nproc)

echo "=== 6. Instalando de forma segura (altinstall) ==="
sudo make altinstall

echo "=== 7. Limpiando archivos temporales ==="
cd ..
rm -rf Python-3.12.2 Python-3.12.2.tgz

echo "=================================================="
echo "¡Instalación completada con éxito!"
echo "Verifica la versión instalada ejecutando:"
echo "python3.12 --version"
echo "=================================================="
