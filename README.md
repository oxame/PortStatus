Script de vérification de l'ouverture de port dans le cadre d'une nouvelle mise en supervision.
Il a pour vocation a être executé directement dans une console 

Les informations a modificé sont :
La communeauté pour corespondre a celle de l'environement

COMMUNITY="public"

la lise des ports suivant la liste de ceux que vous souhaité testé

PORTS=(161 22 80)

Le time out pour le SNMP

TIMEOUT=2

et la liste des IP des ressources a testé.

IPS=(
    "192.168.1.254"
    "192.168.1.10"
    "192.168.1.200"
)

