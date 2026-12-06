# Conception pedagogique - Secret-Key Encryption Lab

## Mise en situation

L'etudiant doit demontrer sa comprehension du chiffrement symetrique :
pourquoi un chiffrement par substitution simple est casse en quelques
minutes, comment utiliser correctement `openssl enc`, pourquoi ECB
fuit de l'information, comment fonctionne le padding, comment une
erreur se propage selon le mode, et surtout : pourquoi un IV mal
choisi (reutilise ou predictible) peut casser un chiffrement par
ailleurs solide (AES).

## Topologie

2 machines SEED, flavor `m1.medium`, meme segment reseau
(`10.9.0.0/24`), plus un routeur (`10.9.0.1`) branche sur ce meme
switch comme simple passerelle internet (il ne separe pas les deux
machines) :

- `workstation` (`10.9.0.5`) : poste de l'etudiant, exercices 1 a 6.1/6.2.
- `oracle` (`10.9.0.80`) : service reseau autonome pour l'exercice 6.3
  (meme adresse que l'enonce officiel).

## Niveaux (20 points, flags fixes - pas d'anti-triche)

1. **Frequency Analysis (3 pts)** - casser un substitution cipher avec
   `freq.py` et `tr`. Flag fixe : `arp`.
2. **Ciphers/Modes (3 pts)** - pratiquer `openssl enc` avec plusieurs
   chiffrements, puis produire un ciphertext precis (cle/IV/plaintext
   fixes). Flag fixe : la valeur hexadecimale du ciphertext.
3. **ECB vs CBC (2 pts)** - chiffrer une image et observer la fuite
   d'information visuelle en ECB. Flag fixe : `ECB`.
4. **Padding PKCS#5 (2 pts)** - observer le padding via `-nopad`. Flag
   fixe : `0b` (11 octets de padding en hexadecimal).
5. **Error Propagation (2 pts)** - corrompre un bit et comparer les 4
   modes. Flag fixe : `OFB` (seul mode sans propagation).
6. **IV reutilise (4 pts)** - attaque a texte clair connu sur OFB,
   valeurs P1/C1/C2 de l'enonce officiel. Flag fixe :
   `Order: Launch a missile!`.
7. **IV predictible (4 pts)** - attaque a texte choisi sur l'oracle
   CBC officiel (non modifie). Flag fixe : `Yes`.

Pourquoi des flags fixes ici (contrairement au TP ARP precedent) :
chaque flag exige de reellement executer la technique de cryptanalyse
(frequency analysis, XOR, attaque sur l'oracle) pour etre obtenu ; la
valeur elle-meme n'a pas besoin de varier par etudiant pour empecher
la triche passive, et cela simplifie fortement le provisioning (pas de
generation par sandbox, pas de pool APG a gerer).

## Fidelite a l'enonce officiel

- Le mot de passe `seed`/`dees`, l'adressage `10.9.0.5`/`10.9.0.80`, et
  les valeurs P1/C1/C2 de la Task 6.2 sont repris tels quels de
  l'enonce SEED Labs.
- L'oracle de la Task 6.3 est le code C++ officiel, non modifie
  (secret de Bob toujours `"Yes"`, exactement comme dans le lab
  original).
- Le ciphertext de la Task 1 est un texte **original** (ecrit pour ce
  TP, pour eviter toute question de droit d'auteur), chiffre avec la
  cle d'exemple donnee dans l'enonce officiel
  (`sxtrwinqbedpvgkfmalhyuojzc`).
- La Task 7 (programmation C/OpenSSL) n'est pas incluse : l'enonce
  officiel la presente lui-meme comme optionnelle.
