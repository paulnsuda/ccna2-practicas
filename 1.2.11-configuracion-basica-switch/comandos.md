# Lab 1.2.11: Configuración básica del switch (Cisco 2960)

Comandos usados en la práctica, por dispositivo y paso.

## S1

### Paso 2: estado inicial

Modo inicial: EXEC usuario (`Switch>`)

```
enable
show running-config
show startup-config
show interfaces vlan 1
show version
```

### Paso 3: cable de red, nombre, contraseñas y aviso

PC-A (FastEthernet0) conectada a S1 (FastEthernet0/6).

Modo inicial: EXEC privilegiado (`Switch#`)

```
show interfaces fastEthernet 0/6
show vlan brief
configure terminal
no ip domain-lookup
hostname S1
enable secret class
banner motd #Unauthorized access is strictly prohibited.#
line console 0
logging synchronous
password cisco
login
exit
service password-encryption
end
```

### Paso 4A: plantilla SDM para IPv6 (requiere reinicio)

Modo inicial: EXEC privilegiado (`S1#`)

```
configure terminal
sdm prefer dual-ipv4-and-ipv6 default
end
copy running-config startup-config
reload
```

### Paso 4B: IP de administración y Telnet

```
configure terminal
interface vlan 1
ip address 192.168.1.2 255.255.255.0
ipv6 address fe80::2 link-local
ipv6 address 2001:db8:acad:1::2/64
no shutdown
exit
ip default-gateway 192.168.1.1
line vty 0 15
password cisco
login
transport input telnet
end
copy running-config startup-config
show ip interface brief
show ipv6 interface brief
show interfaces fastEthernet 0/6
```

## PC-A

### Paso 5: direccionamiento (Desktop > IP Configuration)

- IPv4: 192.168.1.10, máscara 255.255.255.0, gateway 192.168.1.1
- IPv6: 2001:db8:acad:1::10/64, gateway fe80::1

### Paso 6: pruebas desde Command Prompt

```
ping 192.168.1.10
ping 2001:db8:acad:1::10
ping 192.168.1.2
ping 2001:db8:acad:1::2
telnet 192.168.1.2
```

Dentro de la sesión Telnet (S1):

```
enable
copy running-config startup-config
exit
```

## Paso 7: tabla MAC

En PC-A (Command Prompt):

```
ipconfig /all
```

En S1 (`S1#`):

```
clear mac address-table dynamic
show mac address-table
```

En PC-A:

```
ping 192.168.1.2
```

En S1 (`S1#`):

```
show mac address-table
show mac address-table dynamic
show mac address-table static
show mac address-table ?
show vlan brief
```
