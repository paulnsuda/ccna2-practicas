# Lab 2.6.2: Configurar CDP y LLDP (router 4331, switches Cisco 2960)

Conexiones: R1 G0/0/1 a S1 Fa0/5; S1 Fa0/1 a S2 Fa0/1

## Paso 1: configuración básica

### R1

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
ip address 10.22.0.1 255.255.255.0
no shutdown
end
copy running-config startup-config
```

### S1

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
banner motd #Authorized Users Only!#
interface range fastEthernet 0/2-4
shutdown
interface range fastEthernet 0/6-24
shutdown
interface range gigabitEthernet 0/1-2
shutdown
end
copy running-config startup-config
```

### S2

```
enable
configure terminal
hostname S2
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
banner motd #Authorized Users Only!#
interface range fastEthernet 0/2-24
shutdown
interface range gigabitEthernet 0/1-2
shutdown
end
copy running-config startup-config
```

## Paso 2: CDP

En R1:

```
show cdp interface
show cdp neighbors
show cdp entry S1
```

En S1:

```
show cdp traffic
```

IP de administración en S1:

```
configure terminal
interface vlan 1
ip address 10.22.0.2 255.255.255.0
no shutdown
exit
ip default-gateway 10.22.0.1
end
```

IP de administración en S2:

```
configure terminal
interface vlan 1
ip address 10.22.0.3 255.255.255.0
no shutdown
exit
ip default-gateway 10.22.0.1
end
```

En R1:

```
show cdp entry S1
```

Desactivar CDP en R1, S1 y S2:

```
configure terminal
no cdp run
end
```

## Paso 3: LLDP

En R1, S1 y S2:

```
configure terminal
lldp run
end
```

En S1:

```
configure terminal
interface range fastEthernet 0/1, fastEthernet 0/5
lldp transmit
lldp receive
end
```

En S2:

```
configure terminal
interface fastEthernet 0/1
lldp transmit
lldp receive
end
```

Verificación en R1, S1 y S2:

```
show lldp neighbors
```

Detalle en S1:

```
show lldp neighbors detail
```

Guardar en los tres:

```
copy running-config startup-config
```
