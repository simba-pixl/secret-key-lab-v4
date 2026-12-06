Task 6.1/6.2 - Initial Vector (IV) et attaque a texte clair connu
==================================================================

Scenario (enonce officiel SEED Labs) : Bob chiffre deux messages
differents avec AES-128 en mode OFB, en utilisant la MEME cle ET le
MEME IV pour les deux (une erreur classique). Vous (Eve) connaissez le
premier message en clair (P1), mais pas le second (P2, le secret de
Bob).

Plaintext  (P1)       : This is a known message!
Ciphertext (C1, hex)   : a469b1c502c1cab966965e50425438e1bb1b5f9037a4c159
Ciphertext (C2, hex)   : bf73bcd3509299d566c35b5d450337e1bb175f903fafc159

Votre travail :
1. Rappelez-vous qu'en mode OFB : C = P XOR keystream, et que le
   keystream ne depend QUE de la cle et de l'IV (pas du texte clair).
   Puisque C1 et C2 partagent la meme cle et le meme IV, ils partagent
   EXACTEMENT le meme keystream.
2. Vous pouvez donc recuperer P2 sans connaitre la cle, uniquement a
   partir de P1, C1 et C2 :
       P2 = C1 XOR C2 XOR P1   (XOR octet par octet)
3. Le flag a soumettre est EXACTEMENT le texte P2 ainsi recupere.

Astuce : convertissez P1 en hexadecimal, puis faites un XOR octet par
octet des 3 valeurs hexadecimales (vous pouvez vous inspirer de la
fonction xor() de sample_code.py), et reconvertissez le resultat en
texte ASCII.

Question complementaire (non notee) : si on remplacait le mode OFB par
le mode CFB dans ce scenario, quelle part de P2 resterait recuperable
par cette meme technique ? Reflechissez-y avant de regarder la
correction dans l'enonce du niveau.
