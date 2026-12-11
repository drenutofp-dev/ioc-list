# IOC-LIST

Liste d'indicateurs de compromission (adresses IPv4 et réseaux CIDR) à bloquer.

- `ioc-list.txt` : une entrée par ligne (IP seule ou réseau CIDR), triée, sans doublon.

## Mise à jour du 11/12/2026

Source : 6 489 lignes, toutes des IPv4 publiques valides.

- 53 lignes en double supprimées (52 IP, dont 149.34.245.122 présente trois fois).
- 3 110 IP regroupées en 31 réseaux (voir le tableau ci-dessous), 3 326 IP conservées telles quelles.
- Résultat : 3 357 entrées. Chaque IP de la source est couverte.

### Règles d'agrégation

1. Un /24 dont toutes les adresses .1 à .254 sont listées devient le /24 entier.
2. Une plage contiguë ou dense devient le plus petit bloc CIDR qui la contient.
3. Un /24 qui contient au moins 15 IP de la liste devient le /24 entier.

Les IP isolées, ou par petits groupes dispersés dans un /24, restent unitaires.

### Réseaux ajoutés

| Réseau | IP listées / taille | Motif |
|---|---|---|
| `23.129.64.128/27` | 18 / 32 | 18 IP sur .130-.149 |
| `45.83.64.0/22` | 986 / 1024 | 986/1024 IP sur 45.83.64-67 |
| `45.83.130.16/28` | 11 / 16 | .16-.26 contigus |
| `45.133.173.0/24` | 254 / 256 | bloc complet |
| `45.141.84.0/24` | 254 / 256 | bloc complet |
| `45.141.86.0/24` | 254 / 256 | bloc complet |
| `45.141.87.0/24` | 254 / 256 | bloc complet |
| `45.153.160.128/28` | 8 / 16 | 8 IP sur .130-.140 |
| `77.81.136.96/28` | 5 / 16 | 5 IP sur .102-.109 |
| `84.17.42.0/24` | 22 / 256 | 22 IP |
| `84.39.112.64/27` | 9 / 32 | 9 IP sur .75-.94 |
| `85.159.228.96/27` | 6 / 32 | 6 IP sur .109-.123 |
| `85.159.228.128/27` | 7 / 32 | 7 IP sur .139-.147 |
| `88.151.192.112/29` | 6 / 8 | 6 IP sur .112-.119 |
| `89.252.132.40/29` | 6 / 8 | 6 IP sur .40-.46 |
| `138.199.27.224/27` | 8 / 32 | 8 IP sur .224-.251 |
| `142.234.204.0/28` | 7 / 16 | 7 IP sur .4-.11 |
| `147.45.51.48/29` | 7 / 8 | 7 IP sur .48-.55 |
| `149.40.61.192/26` | 12 / 64 | 12 IP sur .200-.250 |
| `156.146.63.0/24` | 19 / 256 | 19 IP |
| `185.220.100.240/28` | 16 / 16 | .240-.255 complet |
| `185.220.101.0/24` | 99 / 256 | 99 IP (runs .21-.63 et .128-.191) |
| `185.220.102.240/28` | 9 / 16 | 10 IP sur .241-.254 |
| `191.101.31.0/26` | 17 / 64 | 17 IP sur .13-.62 |
| `194.26.29.0/24` | 254 / 256 | bloc complet |
| `194.26.69.0/24` | 254 / 256 | bloc complet |
| `194.32.122.48/29` | 5 / 8 | 5 IP sur .49-.54 |
| `195.54.160.0/24` | 254 / 256 | bloc complet |
| `198.147.22.224/28` | 6 / 16 | 6 IP sur .229-.236 |
| `212.102.39.0/24` | 32 / 256 | 32 IP |
| `212.192.31.30/31` | 2 / 2 | .30-.31 |
| `212.192.31.32/28` | 9 / 16 | 9 IP sur .32-.46 |
