# Site de recherche de biens (installable)

Fichiers : index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, biens.json.
Hébergement : n'importe quel hébergeur HTTPS (Netlify, par exemple) pour que l'installation fonctionne.

## Format des données (biens.json)
{
  "num": { "Ouagadougou": "226XXXXXXXX", "Bobo-Dioulasso": "226YYYYYYYY" },
  "biens": [
    {
      "id": "b1",
      "type": "Maison à louer",
      "titre": "Villa 3 chambres avec cour",
      "ville": "Ouagadougou",
      "quartier": "Ouaga 2000",
      "prix": 150000,
      "chambres": 3,
      "desc": "Description du bien.",
      "photos": ["https://exemple.com/photo1.jpg", "https://exemple.com/photo2.jpg"],
      "off": false
    }
  ]
}

Types possibles : Maison à louer, Maison à vendre, Terrain à vendre, Boutique à louer, Boutique à vendre.
"prix" est un nombre en FCFA (loyer mensuel pour les « à louer »). "off": true masque le bien.

## Brancher le site superadmin
Option 1 : le superadmin écrit le fichier biens.json au même endroit que index.html.
Option 2 : changer DATA_URL au début du script d'index.html pour pointer vers l'export JSON du superadmin (il doit autoriser CORS).
