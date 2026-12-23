# Environnement VoIP d’entreprise avec Asterisk et GNS3

Projet du cours de Technologie VoIP (ENSPD) — ENIMELIE ETOUEME Estelle Inès.

## Architecture
| VLAN | Usage | Réseau |
|---|---|---|
| 10 | Voix | 192.168.10.0/24 |
| 20 | Données | 192.168.20.0/24 |
| 30 | Serveur Asterisk (192.168.30.10) | 192.168.30.0/24 |

Switch : port 0 vers R1 (dot1q), 1 vers Asterisk (VLAN 30), 2 vers les softphones (VLAN 10), 3 vers le VPCS (VLAN 20).

## Services
Appels 101, 102, 103 ; file d’attente 600 ; conférence 800 ; mise en attente et transfert.

Les mots de passe sont des valeurs de laboratoire.

## configs/R1.txt

```
interface FastEthernet0/0
 no shutdown
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface FastEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
!
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool VOIX
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip dhcp pool DATA
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
```

## asterisk/pjsip.conf

```
[udp]
type=transport
protocol=udp
bind=0.0.0.0

[ep](!)
type=endpoint
context=interne
disallow=all
allow=ulaw
direct_media=no
[au](!)
type=auth
auth_type=userpass
[ao](!)
type=aor
max_contacts=1

[101](ep)
auth=101
aors=101
[101](au)
username=101
password=Voip101
[101](ao)

[102](ep)
auth=102
aors=102
[102](au)
username=102
password=Voip102
[102](ao)

[103](ep)
auth=103
aors=103
[103](au)
username=103
password=Voip103
[103](ao)
```

## asterisk/extensions.conf

```
[interne]
exten => _10X,1,Dial(PJSIP/${EXTEN},20,tT)
 same => n,Hangup()
exten => 600,1,Answer()
 same => n,Queue(support,t)
exten => 800,1,Answer()
 same => n,ConfBridge(1)
```

## asterisk/queues.conf

```
[support]
strategy=ringall
musicclass=default
member => PJSIP/102
member => PJSIP/103
```
