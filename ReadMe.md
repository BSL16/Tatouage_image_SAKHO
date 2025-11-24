## Tatouage d'Images avec Chiffrement Paillier
Ce projet implémente un algorithme de tatouage d'images en utilisant le chiffrement homomorphe de Paillier. Il est recommandé de l'exécuter sur Google Colab.



# Bibliothèques :
numpy : Manipulation de matrices.
Pillow (PIL) : Chargement et conversion d'images.
matplotlib : Visualisation des images.



# Préparation
Image réelle : Placez votre image dans le dossier et adaptez le nom de fichier dans le code. L'image est convertie en niveaux de gris avec convert("L") pour simplifier le traitement (pixels entre 0 et 255).

Image simulée : Vous pouvez également générer une image avec : image = np.random.randint(0, 256, (512, 512))



# Fonctionnalités Clés
- QIM_modulation : Insère une pré‑marque dans chaque pixel en appliquant une modulation QIM (avec gestion des dépassements pour rester dans [0,255]).
- insertion_watermark : Combine directement le chiffrement du pixel pré‑marqué et du bit watermark via la propriété homomorphe (E(pixel) * E(bit)) et re-randomise le ciphertext pour obtenir la parité souhaitée.
- extraction_watermark_encrypted / extraction_watermark_clear : Permettent d'extraire le watermark respectivement à partir du domaine chiffré (après déchiffrement) et du domaine clair (via QIM_extraction et XOR avec la pré‑marque).




# Utilisation
1. Exécutez le code sur Google Colab ou Jupyter Lab.
2. Adaptez le chemin de l'image si vous utilisez une image réelle, ou simulez une image de 512×512.
3. La taille de la marque et de la pré‑marque est fixée à 256 bits.



# Temps d'éxécution
Le temps pour l'éxécution est estimée à 15 minutes pour chaque test.

# Fichiers images générés 
Aprs exécution, l'image originale, l'image marquée dans le domaine clair et l'image marquée dans le domaine chiffré puis déchiffrée sont  générées.  A la fin de l'exécution,  veuillez trouver dans ce projet les images générées pour Mona Lisa.
