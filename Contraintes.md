Contraintes pour la configuration

Il faut pouvoir limiter l'accès à la configuration.
L'idée est de savoir que tel partie de code n'utilise que ces paramètres et une autre partie de code utilise tel autre ensemble de paramètres.
Cela permet aussi, par exemple, de paramétrer plusieurs accès à la base de donnée, et gérer clairement quel partie de code utilise tel acces.

Les sources de configuration doivent pouvoir être des fichiers avec différents format (properties, xml, yml, etc..)