# Práctica 01: FTP y SFTP sobre AWS EC2

**Estado:** preparación del repositorio. La instancia AWS, las transferencias y sus capturas están pendientes; no se presenta ninguna prueba como realizada.

## Identificación

- Nombre: Ruben Collado
- Usuario de GitHub: `rubencollado2004-hub`
- ID exigido por la práctica (minúsculas, sin guiones): `rubencollado2004hub`
- IPv4 pública de EC2: **pendiente de crear la instancia**
- Región de AWS: **pendiente**

## Arquitectura

![Arquitectura de la práctica](docs/arquitectura-practica01.jpg)

Se desplegará Ubuntu en EC2 con VSFTPD para FTP y OpenSSH para SSH/SFTP. El Security Group permitirá TCP 22, TCP 21 y TCP 40000-40100 para el canal de datos FTP pasivo. El cliente previsto es Windows con FileZilla y terminal.

## Desarrollo paso a paso

### 1. Crear la instancia y el Security Group

En AWS Academy, inicia el laboratorio y abre EC2. Lanza una instancia con:

| Ajuste | Valor |
|---|---|
| Nombre | `tema4-pract01-ec2-ftp-rubencollado2004hub` |
| AMI | Ubuntu Server 22.04 LTS o 24.04 LTS |
| Tipo | `t3a.medium` |
| Par de claves | `vockey` |

Asocia un Security Group con reglas de entrada TCP 22, TCP 21 y TCP 40000-40100. Los requisitos indican origen `0.0.0.0/0`; por seguridad, limita el origen a tu IP siempre que el laboratorio y la conexión lo permitan. El FTP de esta práctica no cifra credenciales ni datos.

Anota la IPv4 pública asignada: se necesitará en los pasos siguientes. No publiques la clave privada `vockey.pem`.

**Captura real pendiente:** `capturas/01-ec2-security-group.png`. Debe mostrar nombre, estado `Running`, IPv4 pública y reglas del Security Group.

### 2. Conectarse y personalizar el hostname

Desde PowerShell, en la carpeta que contiene `vockey.pem`:

```powershell
ssh -i .\vockey.pem ubuntu@IP_PUBLICA
```

En la instancia:

```bash
sudo hostnamectl set-hostname ftp-rubencollado2004hub
exec bash
hostname
uname -a
```

**Captura real pendiente:** `capturas/02-ssh-conectado.png`, con el prompt `ubuntu@ftp-rubencollado2004hub` y las salidas anteriores.

### 3. Instalar VSFTPD

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install vsftpd -y
sudo systemctl status vsftpd
```

### 4. Crear el grupo y el usuario FTP

```bash
sudo groupadd grupo_rubencollado2004hub
sudo adduser ftp_rubencollado2004hub
sudo usermod -aG grupo_rubencollado2004hub ftp_rubencollado2004hub
groups ftp_rubencollado2004hub
id ftp_rubencollado2004hub
```

Durante `adduser`, establece una contraseña segura y completa el nombre del usuario con `Ruben Collado`.

**Captura real pendiente:** `capturas/03-usuarios-grupos.png`.

### 5. Configurar FTP local y el banner

Haz una copia de seguridad y edita el fichero en EC2:

```bash
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
sudo nano /etc/vsftpd.conf
```

Comprueba que estas directivas estén activas, sin `#`:

```text
local_enable=YES
write_enable=YES
ftpd_banner=Servidor FTP de Ruben Collado (rubencollado2004hub)
```

### 6. Configurar el modo pasivo para EC2

Añade o ajusta en `/etc/vsftpd.conf`:

```text
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
pasv_address=IP_PUBLICA_REAL_DE_EC2
```

Sustituye el valor de `pasv_address` por la IPv4 pública real de la instancia, sin comillas ni texto de ejemplo. Reinicia y comprueba el servicio:

```bash
sudo systemctl restart vsftpd
sudo systemctl status vsftpd
```

La IP pública se anuncia al cliente durante la negociación pasiva; si se anunciara la IP privada de EC2, el cliente desde Internet no podría abrir el canal de datos.

### 7. Preparar el fichero de prueba y probar FileZilla en pasivo

Antes de transferirlo, actualiza `evidencias/prueba_rubencollado2004hub.txt` con la fecha/hora real de la prueba y la IPv4 pública de EC2.

En FileZilla, crea un sitio con:

- Protocolo FTP, servidor `IP_PUBLICA`, puerto `21`.
- Cifrado: solo FTP plano (inseguro), según exige la práctica.
- Acceso normal, usuario `ftp_rubencollado2004hub` y la contraseña elegida.
- Opciones de transferencia: modo pasivo.

Conecta, comprueba el listado, sube el fichero de prueba y descárgalo de nuevo. No guardes la contraseña en el cliente si no es necesario.

**Captura real pendiente:** `capturas/04-filezilla-pasivo.png`. Debe mostrar el banner, `227 Entering Passive Mode`, el listado y el fichero transferido.

### 8. Probar FTP desde la línea de comandos en modo activo

En Windows, desde la carpeta que contiene el fichero de prueba:

```text
ftp IP_PUBLICA
```

Inicia sesión con `ftp_rubencollado2004hub` y ejecuta:

```text
ls
put prueba_rubencollado2004hub.txt
get prueba_rubencollado2004hub.txt
bye
```

El cliente `ftp.exe` de Windows usa modo activo. La autenticación puede funcionar aunque `ls` o `get` fallen si el Firewall de Windows o el router impiden que el servidor abra el canal de datos hacia el PC. Registra esa incidencia y su resultado real; no afirmes que la transferencia tuvo éxito si no ocurrió.

**Captura real pendiente:** `capturas/05-ftp-cli.png`.

### 9. Probar SFTP y descargar evidencias reales

En EC2, por SSH, genera el estado del servidor:

```bash
{
  echo "=== FECHA Y HOST ==="
  date
  hostname
  echo "=== USUARIOS Y GRUPOS ==="
  id ftp_rubencollado2004hub
  getent group grupo_rubencollado2004hub
  echo "=== PUERTOS EN ESCUCHA ==="
  sudo ss -tulpn | grep -E 'vsftpd|sshd'
  echo "=== ESTADO SERVICIO VSFTPD ==="
  sudo systemctl is-active vsftpd
} > /home/ubuntu/estado_servidor.txt
```

Desde PowerShell local, en la raíz de este repositorio:

```powershell
New-Item -ItemType Directory -Force config, evidencias | Out-Null
sftp -i .\vockey.pem ubuntu@IP_PUBLICA
```

Dentro de `sftp>`:

```text
get /etc/vsftpd.conf config/vsftpd.conf
get /home/ubuntu/estado_servidor.txt evidencias/estado_servidor.txt
bye
```

El fichero local `config/vsftpd.conf` debe ser el que se descargue de la instancia configurada; el que está ahora en la carpeta es solo una plantilla inicial.

**Captura real pendiente:** `capturas/06-sftp.png`.

### 10. Comparativa FTP y SFTP

1. **¿Qué protocolo cifra credenciales y datos?** SFTP los protege dentro del canal SSH. FTP tradicional no cifra ninguno; FTPS es otra extensión distinta y no es lo probado aquí.
2. **¿Sobre qué servicio y puerto funciona SFTP?** Sobre SSH, TCP 22 por defecto.
3. **¿Qué riesgos tiene FTP?** Usuario, contraseña y contenido viajan en claro y pueden ser observados o modificados en tránsito. Además, el canal de datos separado complica el filtrado de red y la configuración de NAT/firewalls.
4. **¿En qué difieren los modos activo y pasivo, y por qué `pasv_address` en EC2?** En activo el servidor inicia el canal de datos hacia el cliente; en pasivo el cliente inicia ambos canales hacia puertos anunciados por el servidor. EC2 recibe por NAT, por lo que VSFTPD debe anunciar la IPv4 pública alcanzable, no la privada.
5. **¿Qué ventajas ofrece SFTP en producción/nube?** Cifra autenticación y datos, usa un único canal SSH más sencillo de filtrar, y permite integrarse con claves y controles de acceso SSH. Debe protegerse la clave/credenciales y limitarse el acceso de red.

### 11. Cierre y revisión

Cuando se complete el laboratorio, actualiza este README con región, IPv4 utilizada, resultados de las pruebas e incidencias observadas. Revisa que no se hayan añadido claves privadas, contraseñas ni datos sensibles antes de publicar el repositorio.

## Estructura

```text
practica01-ftp-sftp-aws/
├── README.md
├── requisitos-practica01-ftp-sftp-aws.md
├── config/
│   └── vsftpd.conf
├── evidencias/
│   ├── prueba_rubencollado2004hub.txt
│   └── estado_servidor.txt             (pendiente de descargar desde EC2)
├── docs/
│   └── arquitectura-practica01.jpg
└── capturas/
    ├── 01-ec2-security-group.png
    ├── 02-ssh-conectado.png
    ├── 03-usuarios-grupos.png
    ├── 04-filezilla-pasivo.png
    ├── 05-ftp-cli.png
    └── 06-sftp.png
```

Las seis capturas y `evidencias/estado_servidor.txt` se añadirán únicamente cuando existan como resultados reales de la práctica.
