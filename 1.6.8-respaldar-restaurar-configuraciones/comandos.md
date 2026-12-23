# Lab 1.6.8: Respaldar y restaurar configuraciones (router 4331, switch Cisco 2960)

## PC-A (servidor TFTP)

- IPv4: 192.168.1.3, máscara 255.255.255.0, gateway 192.168.1.1
- Conexiones: PC-A Fa0 a S1 Fa0/6; R1 G0/0/1 a S1 Fa0/5

## Paso 2: configuración básica de R1

```
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret class
line console 0
password cisco
login
line vty 0 4
password cisco
login
exit
service password-encryption
banner motd #Unauthorized access is prohibited.#
interface gigabitEthernet 0/0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
end
copy running-config startup-config
show ip interface brief
```

## Paso 3: configuración básica de S1

```
enable
configure terminal
hostname S1
no ip domain-lookup
enable secret class
line console 0
password cisco
login
line vty 0 15
password cisco
login
exit
service password-encryption
banner motd #Unauthorized access is prohibited.#
interface range fastEthernet 0/1-4
shutdown
interface range fastEthernet 0/7-24
shutdown
interface range gigabitEthernet 0/1-2
shutdown
interface vlan 1
ip address 192.168.1.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.1.1
end
copy running-config startup-config
```

Pruebas desde PC-A:

```
ping 192.168.1.11
ping 192.168.1.1
```

## Paso 4: respaldar y restaurar S1 con TFTP

En PC-A: Services > TFTP en On. Servidor TFTP: 192.168.1.3

Respaldo de S1 (archivo `S1-confg`):

```
copy ?
copy running-config tftp:
```

Copia modificada (archivo `Switch-confg.txt`):

```
configure terminal
hostname Switch1
end
copy running-config tftp:
configure terminal
hostname S1
end
```

Restauración (primero `Switch-confg.txt`, después `S1-confg`):

```
copy tftp: running-config
copy tftp: running-config
copy running-config startup-config
```

## Paso 5: respaldar y restaurar R1 con TFTP

Respaldo (servidor 192.168.1.3, archivo `R1-confg`):

```
copy running-config tftp:
```

Borrado y reinicio:

```
erase startup-config
reload
```

IP temporal para llegar al servidor:

```
enable
configure terminal
interface gigabitEthernet 0/0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
end
ping 192.168.1.3
```

Restauración (archivo `R1-confg`):

```
copy tftp: running-config
show running-config
copy running-config startup-config
```

## Paso 6: respaldar y restaurar R1 con la memoria flash

Respaldo (archivo `R1-running-config-backup`):

```
copy running-config startup-config
show file systems
copy running-config flash:
dir flash:
```

Borrado y reinicio:

```
erase startup-config
reload
```

Restauración:

```
enable
copy flash: running-config
show ip interface brief
```

Encender la interfaz y guardar:

```
configure terminal
interface gigabitEthernet 0/0/1
no shutdown
end
show ip interface brief
ping 192.168.1.3
copy running-config startup-config
```
