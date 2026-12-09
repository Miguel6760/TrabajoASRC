# Guía de Instalación y Despliegue de Criptografía Híbrida (TLS 1.3 e IKEv2)

Este documento detalla el procedimiento completo para instalar, configurar y desplegar un servidor web **NGINX (TLS 1.3)** y una pasarela VPN **strongSwan (IPsec / IKEv2)** utilizando esquemas de intercambio de claves híbridos (clásico + postcuántico), alineados con las recomendaciones de la guía **CCN-TEC 009 BP/37** del Centro Criptológico Nacional.

## 1. Arquitectura y Requisitos Previos

### 1.1. Matriz de Algoritmos Recomendados

| Componente | Perfil Estándar (Rendimiento) | Perfil Conservador (LWE sin estructura) | 
| ----- | ----- | ----- | 
| **KEM Postcuántico** | `ML-KEM-768` / `ML-KEM-1024` (FIPS 203) | `FrodoKEM-640` / `FrodoKEM-976` (ISO/IEC 18033-2 AMD 2) | 
| **Intercambio Clásico** | `X25519` / `ECDH P-384` | `X25519` / `ECDH P-384` | 
| **Cifrado Simétrico y Hash** | `AES-256-GCM` + `SHA-384` | `AES-256-GCM` + `SHA-384` | 
| **Estándares de Protocolo** | TLS 1.3 (`draft-ietf-tls-hybrid-design`), IKEv2 (`RFC 9370`) | TLS 1.3 (`oqs-provider`), IKEv2 (`RFC 9370` + `RFC 8784`) | 

### 1.2. Requisitos del Sistema Base

Se asume un entorno Linux basado en **Ubuntu 26.04 LTS** con privilegios de `root` o `sudo`.

Actualice el sistema e instale las herramientas base de compilación y red:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential cmake ninja-build git pkg-config \
    libssl-dev libpcre2-dev zlib1g-dev curl tcpdump

```

## 2. Despliegue del Servidor Web con TLS 1.3 Híbrido (NGINX + OpenSSL 3.5+)

### 2.1. Verificación o Instalación de OpenSSL 3.5+

OpenSSL 3.5 incorpora soporte nativo para **ML-KEM** en grupos híbridos TLS 1.3. Compruebe la versión instalada en su sistema:

```bash
openssl version
openssl list -tls-groups | grep -iE "MLKEM"

```

Si su distribución ya dispone de OpenSSL 3.5+ y muestra grupos como `X25519MLKEM768` y `SecP384r1MLKEM1024`, puede pasar directamente a la sección **2.2**

### 2.2. Instalación y Configuración de NGINX

Instale NGINX (asegúrese de que esté enlazado con OpenSSL 3.5+ mediante `nginx -V 2>&1 | grep -i openssl`):

```bash
sudo apt install -y nginx

```

### 2.3 Gestión de certificados

En este caso de prueba utilizaremos certificados autofirmados. Los creamos ejecutando lo siguiente:

```bash
sudo mkdir -p /etc/nginx/ssl

sudo openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 \
  -nodes -days 365 \
  -keyout /etc/nginx/ssl/servidor.key \
  -out /etc/nginx/ssl/servidor.crt \
  -subj "/CN=192.168.1.50" \
  -addext "subjectAltName=IP:192.168.1.50,IP:127.0.0.1,DNS:localhost"

sudo chmod 600 /etc/nginx/ssl/servidor.key
```

Modifica el archivo `/etc/nginx/nginx.conf` y edita o agrega las siguientes líneas:

```nano
server_tokens off
ssl_protocols TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256;
ssl_ecdh_curve X25519MLKEM768:SecP384r1MLKEM1024:X25519:secp384r1;
```

Crea el archivo `/etc/nginx/conf.d/pqc.conf`. Es fundamental declarar `ssl_ecdh_curve` en el bloque `http` (o en el `default_server`), ya que OpenSSL negocia los grupos antes de procesar la extensión SNI:

```nano
server {
    listen 443 ssl default_server;
    http2 on;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/servidor.crt;
    ssl_certificate_key /etc/nginx/ssl/servidor.key;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

```

Valide la sintaxis y reinicie el servicio:

```
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx

```

### 2.4. Verificación del Servidor Web TLS 1.3 Híbrido

Ejecute una prueba de conexión forzando el grupo híbrido y compruebe que el *handshake* negocia el KEM postcuántico:

```
# Prueba para ML-KEM
openssl s_client -connect portal.ejemplo.es:443 -servername portal.ejemplo.es \
    -tls1_3 -groups X25519MLKEM768 </dev/null 2>/dev/null | grep -iE "Protocol|Cipher|group"

```

**Resultado esperado:**

```
Protocol  : TLSv1.3
Cipher    : TLS_AES_256_GCM_SHA384
Negotiated TLS1.3 group: X25519MLKEM768

```

## 3. Despliegue de Túnel VPN IPsec / IKEv2 Híbrido (strongSwan)

El despliegue VPN combina **RFC 9370** (múltiples intercambios de clave mediante mensajes `IKE_INTERMEDIATE`) con **RFC 8784** (mezcla de claves precompartidas postcuánticas o PPK) como capa adicional de defensa en profundidad.

### 3.1. Instalación de strongSwan con Soporte PQC

Instale `strongswan-swanctl` y los plugins de criptografía moderna (strongSwan 6.0+ incluye soporte nativo para ML-KEM mediante el plugin `ml` y soporte FrodoKEM mediante el plugin `frodo` o `oqs`):

```
sudo apt install -y strongswan-swanctl charon-systemd libstrongswan-extra-plugins

```

Verifique los plugins cargados y los algoritmos KEM disponibles:

```
sudo systemctl enable --now strongswan
sudo swanctl --stats | grep -i "loaded plugins"
sudo swanctl --list-algs | grep -iE "ML_KEM|FRODO"

```

Permitimos en el firewall los puertos de negociación IKEv2 y el protocolo ESP en ambos equipos:

```bash
sudo ufw allow 500/udp
sudo ufw allow 4500/udp
```

> **Nota:** Si los paquetes de su distribución no incluyen los plugins `ml` o `frodo`, compile strongSwan desde el código fuente habilitando `--enable-ml` y `--enable-frodo` (o `--enable-oqs` si utiliza `liboqs`).

### 3.2. Preparación de Certificados y Clave PPK (RFC 8784)

1. Generamos los certificados para la encriptación del tunel:

```bash

# Genera la CA raíz privada
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 \
  -nodes -days 1825 \
  -keyout ca.key -out ca.crt \
  -subj "/CN=VPN-PQC-Root-CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"


# Genera el certificado y la clave para el Extremo 1
openssl req -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 \
  -nodes -keyout gw1.key -out gw1.csr \
  -subj "/CN=192.168.56.25"

openssl x509 -req -in gw1.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out gw1.crt -days 365 \
  -extfile <(printf "subjectAltName=IP:192.168.1.10\nextendedKeyUsage=serverAuth,clientAuth\nkeyUsage=critical,digitalSignature")


# Genera el certificado y la clave para el Extremo 2
openssl req -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 \
  -nodes -keyout gw2.key -out gw2.csr \
  -subj "/CN=192.168.56.26"

openssl x509 -req -in gw2.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out gw2.crt -days 365 \
  -extfile <(printf "subjectAltName=IP:192.168.1.20\nextendedKeyUsage=serverAuth,clientAuth\nkeyUsage=critical,digitalSignature")


```
2. Coloque los certificados de los extremos en `/etc/swanctl/x509/`, las claves privadas en `/etc/swanctl/private/` y el certificado de la CA en `/etc/swanctl/x509ca/`. ( ca.crt en /etc/swanctl/x509ca/, gw1.crt en /etc/swanctl/x509/ y gw1.key (con chmod 600) en /etc/swanctl/private/ )

3. Genere una clave precompartida postcuántica (PPK) de al menos 256 bits de entropía para compartirla por un canal seguro entre ambas pasarelas:

```
openssl rand -hex 32

```

### 3.3. Configuración de `/etc/swanctl/swanctl.conf`

Configure la conexión en ambos extremos (ajustando las direcciones IP, certificados e identificadores locales/remotos). Es **imprescindible habilitar `fragmentation = yes` (RFC 7383)** para evitar la pérdida de paquetes UDP debido al tamaño de las claves públicas de ML-KEM y FrodoKEM.

```
connections {
    vpn-pqc-site2site {
        version = 2
        local_addrs = 198.51.100.10
        remote_addrs = 203.0.113.20

        # Obligatorio para transportar claves públicas PQC sin descartes por MTU
        fragmentation = yes

        # Propuesta híbrida RFC 9370: AES-256-GCM + SHA-384 + X25519/ECP384 + ML-KEM
        # Para perfil conservador FrodoKEM: sustituir ke1_mlkem768 por ke1_frodo976aes
        proposals = aes256gcm16-prfsha384-x25519-ke1_mlkem768,aes256gcm16-prfsha384-ecp384-ke1_mlkem1024

        # Capa adicional RFC 8784 (Post-quantum Preshared Key)
        ppk_id = ppk-ccn-enlace01
        ppk_required = yes

        local {
            auth = pubkey
            certs = gw-madrid.crt
            id = gw-madrid.ejemplo.es
        }
        remote {
            auth = pubkey
            id = gw-sevilla.ejemplo.es
        }

        children {
            red-interna {
                local_ts = 10.10.0.0/16
                remote_ts = 10.20.0.0/16

                # Incluir intercambio híbrido también en el rekeying de CHILD_SA (PFS)
                esp_proposals = aes256gcm16-x25519-ke1_mlkem768
                rekey_time = 1h
                start_action = start
            }
        }
    }
}

secrets {
    ppk-enlace01 {
        id = ppk-ccn-enlace01
        # Sustituir por el valor hexadecimal generado con 'openssl rand -hex 32'
        secret = 0x9f4a8c2e1b7d6f0a3c5e8b2d4f6a1c9e7b3d5f8a2c4e6b1d9f0a3c5e7b2d4f6a
    }
}

```

### 3.4. Carga de Configuración, Inicio y Verificación del Túnel

Asegúrese de que el cortafuegos permite los puertos **UDP 500** (IKE), **UDP 4500** (NAT-T) y el protocolo **ESP (IP 50)**, y cargue la configuración:

```
sudo swanctl --load-all
sudo swanctl --initiate --child red-interna

```

Inspeccione las asociaciones de seguridad activas y los registros del sistema:

```
sudo swanctl --list-sas
sudo journalctl -u strongswan --no-pager -n 30 | grep -iE "KE1|ML_KEM|FRODO|PPK"

```

**Resultado esperado en `swanctl --list-sas`:**

* Estado de la IKE_SA: `ESTABLISHED`

* Algoritmos negociados: `AES_GCM_16-256/PRF_HMAC_SHA2_384/CURVE_25519/KE1_ML_KEM_768`

* Registro de `charon`: `using PPK for PPK_ID 'ppk-ccn-enlace01'`

## 4. Cripto-agilidad y Mantenimiento Operativo

Para cumplir con los requisitos de cripto-agilidad y el calendario de transición del CCN (**pilotos híbridos hasta diciembre de 2026** y **migración de sistemas de riesgo alto hasta diciembre de 2030**):

1. **Gestión desacoplada de algoritmos:** Mantenga la selección de algoritmos exclusivamente en los ficheros de configuración (`openssl.cnf`, `nginx.conf`, `swanctl.conf`) y automatice su despliegue mediante Ansible o Terraform para conmutar rápidamente entre `ML-KEM`, `FrodoKEM` o futuros estándares como `HQC-KEM`.

2. **Pruebas de red y *middleboxes*:** Verifique el comportamiento de cortafuegos perimetrales, balanceadores L4/L7 y sistemas IDS/IPS ante paquetes `ClientHello` de mayor tamaño (\~2,2 KB con ML-KEM) y mensajes `IKE_INTERMEDIATE` fragmentados.

3. **Inventario Criptográfico (CBOM):** Documente las versiones de OpenSSL, strongSwan, grupos híbridos activos y políticas de rotación de claves PPK y certificados en un repositorio centralizado.

4. **Siguiente fase (Firmas Digitales):** Una vez consolidado el intercambio de claves híbrido frente a ataques *Harvest Now, Decrypt Later*, planifique la incorporación de certificados X.509 con firmas híbridas (ECDSA + ML-DSA) conforme los clientes y la PKI corporativa soporten dichos formatos.
