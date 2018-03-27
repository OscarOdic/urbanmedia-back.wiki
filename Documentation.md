# Authorization
Certaines requetes necessites une basic auth (Username + Password)

# User

## GET  /user/_:username_
Retourne les details d'un user à partir de son _username_

Exemple :
```json
{
  "userName": "oscar",
  "bio":"ma super bio",
  "follow":[
    {
      "id":1,
      "name":"piscine abandonnée de compiègne",
      "latitude":49.4242132,"longitude":2.8292945,
      "whoAdded":"oscar"
    }
  ]
}
```

## POST  /user/new
* content-type = `application/x-www-form-urlencoded`
    * username 
    * password
    * bio (Optionnel)

Permet d'ajouter un nouveau user dans l'application

## POST  /user/login
* content-type = `application/x-www-form-urlencoded`
    * username 
    * password

Check si un login est correct ou non (renvoie un booleen)

# Geolocation

## GET  /geoloc?northeast=_latitude_,_longitude_&southwest=_latitude_,_longitude_
Retourne une liste de lieux dans la zone défini en paramètres (nord-est, sud-ouest)

Example:
```json
[
  {
    "id":1,
    "name":"piscine abandonnée de compiègne",
    "latitude":49.4242132,
    "longitude":2.8292945,
    "whoAdded":"oscar"
  }
]
```

# Place

## GET  /place/_:placeid_
Retourne tous les details d'un lieu à partir de son id (que l'on peut retrouver avec la requete précedente

Exemple :
```json
{
  "id":1,
  "name":"piscine abandonnée de compiègne",
  "whoAdded":"oscar",
  "comments":[
    {
      "id":1,
      "user":"oscar",
      "message":"C'est sympa ici."
    }
  ],
  "warnings":[
    {
      "id":1,
      "user":"oscar",
      "message":"Attention aux débris !"
    }
  ]
}
```

## POST  /place/add
_Necessite une authentification_

* content-type = `application/x-www-form-urlencoded`
    * name 
    * latitude
    * longitude

Permet d'ajouter un nouveau lieu dans l'application

## POST  /place/_:placeid_/follow
_Necessite une authentification_

Permet à l'utilisateur connecté de suivre le lieu en question

## POST  /place/_:placeid_/unfollow
_Necessite une authentification_

Permet à l'inverse, d'arrêter de suivre le lieu

# Media

## POST  /place/_:placeid_/image/upload
_Necessite une authentification_

* content-type = `multipart/form-data`
    * image: Un fichier au format image

Permet d'ajouter une image dans l'application au lieu en question

## POST  /place/_:placeid_/song/upload
_Necessite une authentification_

* content-type = `multipart/form-data`
    * song: Un fichier au format mp3

Permet d'ajouter un son dans l'application au lieu en question

## POST  /place/_:placeid_/video/upload
_Necessite une authentification_

* content-type = `multipart/form-data`
    * video: Un fichier au format mp4

Permet d'ajouter une video dans l'application au lieu en question

## GET  /place/_:placeid_/images
Retourne la liste des images (id + lien vers le media)

Exemple :
```json
[
  {
    "id":1,
    "author":"oscar",
    "media":"http://http://vps340966.ovh.net:9000/image/image1.png"
  }
]
```

## GET  /place/_:placeid_/songs
Retourne la liste des sons (id + lien vers le media)

Exemple :
```json
[
  {
    "id":1,
    "author":"oscar",
    "media":"http://http://vps340966.ovh.net:9000/image/song1.mp3"
  }
]
```

## GET  /place/_:placeid_/videos
Retourne la liste des videos (id + lien vers le media)

Exemple :
```json
[
  {
    "id":1,
    "author":"oscar",
    "media":"http://http://vps340966.ovh.net:9000/image/video1.mp4"
  }
]
```

## DELETE  /image/_:imageid_
_Necessite une authentification est d'être l'auteur de l'image_

Supprime l'image de l'application à partir de son id

## DELETE  /song/_:songid_
_Necessite une authentification est d'être l'auteur du son_

Supprime le son de l'application à partir de son id

## DELETE  /video/_:videoid_
_Necessite une authentification est d'être l'auteur de la video_

Supprime la video de l'application à partir de son id

# Reaction

## POST  /place/_:placeid_/comment/add
_Necessite une authentification_

* content-type = `application/x-www-form-urlencoded`
    * message: Le message contenu dans le commentaire

Ajoute un commentaire sur le lieu en question

## POST  /comment/_:commentid_/edit
_Necessite une authentification et d'être l'auteur du commentaire_

* content-type = `application/x-www-form-urlencoded`
    * message: Le nouveau message

Permet d'editer un commentaire à partir de son id

## DELETE  /comment/_:commentid_

_Necessite une authentification et d'être l'auteur du commentaire_

Supprime un commentaire à partir de son id

## POST  /place/_:placeid_/warning/add
_Necessite une authentification_

* content-type = `application/x-www-form-urlencoded`
    * message: Le message contenu dans le warning

Ajoute un warning sur le lieu en question

## DELETE  /warning/_:warningid_

_Necessite une authentification et d'être l'auteur du warning_

Supprime un warning à partir de son id