# Configuración de LDAP

## 1. ¿Qué es LDAP?

LDAP (Lightweight Directory Access Protocol) es un protocolo utilizado para acceder y gestionar servicios de directorio en una red. Permite centralizar la información de usuarios, grupos y recursos, facilitando la autenticación y administración.

---

## 2. Arquitectura creada

Se implementó un servidor LDAP con el dominio:

dc=empresa,dc=com

Se organizaron los recursos en unidades organizativas (OU):

* IT
* Soporte
* Finanzas

---

## 3. Estructura creada

### OU:

* IT
* Soporte
* Finanzas

### Grupos:

* developers
* support
* finanzas

### Usuarios:

* dev1
* dev2
* sup1
* fin1

---

## 4. Comandos utilizados

### Instalación

* sudo apt install slapd ldap-utils

### Configuración

* dpkg-reconfigure slapd

### Agregar estructura

* ldapadd -x -D cn=admin,dc=empresa,dc=com -W -f archivo.ldif

### Verificación

* ldapsearch -x -b dc=empresa,dc=com
* getent passwd
* getent group
* id usuario

### Autenticación

* su - usuario

---

## 5. Validación

Se validó la configuración con:

ldapsearch -x -b dc=empresa,dc=com

También se comprobó el acceso de los usuarios mediante autenticación en el sistema.

---

## 6. Evidencias

Se incluyen capturas de:

* Instalación de OpenLDAP
* Configuración del dominio
* Creación de usuarios
* Pruebas de autenticación
* Validación con ldapsearch
