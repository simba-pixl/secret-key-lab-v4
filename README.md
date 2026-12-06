# TP Securite des Systemes - Secret-Key Encryption Lab (SEED Labs)

Scenario CyberRangeCZ adapte du **SEED Labs "Secret-Key Encryption Lab"**
(Wenliang Du) : substitution cipher / frequency analysis, chiffrements
et modes avec `openssl enc`, ECB vs CBC, padding PKCS#5, propagation
d'erreur, et deux erreurs classiques d'utilisation de l'IV (Initial
Vector) : reutilisation (known-plaintext attack) et predictibilite
(chosen-plaintext attack via un oracle reseau).

**Ce scenario n'utilise PAS de mecanisme anti-triche** : tous les flags
sont fixes et identiques pour chaque sandbox (pas de variables APG,
`provisioning/requirements.yml`/`variables.yml` n'existe pas).

## Topologie

| Machine | Image | Flavor | IP | Role |
|---|---|---|---|---|
| workstation | seed | m1.medium | 10.9.0.5 | Poste de l'etudiant, tous les exercices |
| oracle | seed | m1.medium | 10.9.0.80 | Service reseau (port 3000) pour Task 6.3 |
| router | debian-12-x86_64 | m1.medium | 10.9.0.1 | Passerelle internet uniquement |

Les 3 machines sont sur le **meme segment reseau** (`lan-switch`,
`10.9.0.0/24`), meme adressage que l'enonce officiel (`10.9.0.5` pour le
poste de l'etudiant, `10.9.0.80` pour l'oracle - `nc 10.9.0.80 3000`
fonctionne telle quelle). Le routeur est branche sur le meme switch, il
ne separe pas les deux machines : il sert uniquement de passerelle
internet.

## Comptes

| Compte | Qui l'utilise | Droits |
|---|---|---|
| `ubuntu` (`mgmt_user`) | la plateforme (Ansible, cle SSH) | sudo |
| `seed` / `dees` | l'etudiant, sur `workstation` uniquement | sudo |

Le compte `seed` / `dees` (identifiants par defaut des VM SEED Labs)
est cree avec sudo sur `workstation` par le role Ansible officiel
**user-access** (voir `provisioning/requirements.yml`). La machine
`oracle` n'a pas de compte etudiant : seul le port 3000 est utilise.

## Niveaux et bareme (20 points, flags fixes)

| Niveau | Tache SEED Labs | Points | Flag |
|---|---|---|---|
| Frequency Analysis | Task 1 | 3 | `arp` |
| Ciphers/Modes (openssl enc) | Task 2 | 3 | ciphertext hex fixe |
| ECB vs CBC | Task 3 | 2 | `ECB` |
| Padding PKCS#5 | Task 4 | 2 | `0b` |
| Error Propagation | Task 5 | 2 | `OFB` |
| IV reutilise (known-plaintext) | Task 6.1/6.2 | 4 | `Order: Launch a missile!` |
| IV predictible (oracle) | Task 6.3 | 4 | `Yes` |

Plus les niveaux **Introduction** et **Acces a l'environnement** (non
notes). Penalites d'indices : de -0,5 a -2 points selon la difficulte
du niveau. Duree estimee : ~85 minutes.

La Task 7 (programmation avec la bibliotheque crypto, en C/OpenSSL) de
l'enonce officiel n'est **pas incluse** dans ce scenario : le PDF
original la presente lui-meme comme optionnelle ("Students should
check with their professors to see whether this task is required for
their courses or not").

## Fichiers fournis a l'etudiant (sur `workstation`, `~/lab-crypto/`)

- `task1/` : `ciphertext.txt` (texte original ecrit pour ce TP, chiffre
  avec la cle d'exemple de l'enonce officiel), `freq.py` (officiel SEED
  Labs), `words.txt` (dictionnaire anglais).
- `task3/` : `pic_original.bmp` (image officielle SEED Labs).
- `task5/` : `plaintext_big.txt` (>= 1000 octets).
- `task6/` : `README.txt` (valeurs P1/C1/C2 de l'enonce officiel),
  `sample_code.py` (officiel SEED Labs, fonction XOR).

Les taches 2 et 4 ne necessitent aucun fichier : toutes les commandes
et valeurs (cle/IV) sont donnees directement dans l'enonce du niveau.

## Oracle de chiffrement (Task 6.3)

Code **officiel et non modifie** du SEED Lab
(`provisioning/roles/oracle/files/encryption_oracle/`, AES-128-CBC,
IV predictible, secret de Bob fixe a `"Yes"`), compile a chaque
deploiement (`make`, necessite `build-essential` + `libssl-dev`,
installes automatiquement) et expose en service systemd sur le port
3000 de la machine `oracle`.

## Deploiement

1. Importer ce depot comme Sandbox Definition.
2. Importer `training.json` comme definition de training (lineaire).
3. Creer une instance de training et lancer : aucun pool de variables
   n'est necessaire (pas d'APG sur ce scenario).

## Licence

- Le code (topologie, Ansible) est sous licence MIT.
- Le scenario pedagogique (`training.json`, `game_design.md`) est sous
  licence Creative Commons Attribution 4.0 (CC BY 4.0).
- Le contenu technique du TP est adapte de : **SEED Labs - Secret-Key
  Encryption Lab**, Copyright (c) 2018 Wenliang Du, sous licence
  Creative Commons Attribution-NonCommercial-ShareAlike 4.0
  International (CC BY-NC-SA 4.0) (voir `ATTRIBUTION.txt`). Le code de
  l'oracle de chiffrement (`encryption_oracle/`) est repris tel quel
  (Jiamin Shen), meme licence.
- La structure du depot (topology.yml / provisioning / training.json)
  s'inspire des scenarios `library-arp-poisoning` et
  `library-dns-rebinding` (MUNI, CC BY 4.0).
