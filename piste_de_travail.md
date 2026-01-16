# Pistes de travail Kubernetes

## Volume et persistance

**Quel est le rôle d’un volume dans un déploiement Kubernetes ?**

Un volume dans Kubernetes permet de stocker des données de manière persistante ou partagée entre les pods. Contrairement au stockage local éphémère des pods, un volume peut survivre au redémarrage d’un pod et fournir un espace de stockage stable pour des bases de données, des fichiers de configuration, ou des logs.

**Que signifie la mention storageClassName dans un PVC, et que peut-elle impliquer côté cloud ?**

La propriété storageClassName dans un PersistentVolumeClaim (PVC) définit la classe de stockage utilisée pour provisionner le volume.
Côté cloud, elle peut influencer :

Le type de disque (SSD vs HDD, IOPS, performance, etc.)

Le mode de provisionnement (dynamique ou statique)

La réplication ou la zone de disponibilité (ex. multi-AZ sur AWS, GCP ou Azure)

**Que se passe-t-il si le pod MySQL disparaît ?**

Si le pod MySQL disparaît :

Les données stockées dans un volume éphémère seraient perdues.

Si les données sont dans un PersistentVolume (PV) lié à un PVC, le PV reste attaché, et un nouveau pod peut récupérer les données en se réassociant au PVC.

**Qu’est-ce qui relie un PersistentVolumeClaim à un volume physique ?**

Le PersistentVolumeClaim (PVC) agit comme un contrat entre le pod et un PV :

Le PVC spécifie la taille, le mode d’accès et la storageClassName.

Kubernetes lie dynamiquement le PVC à un PV disponible correspondant à ces critères.

C’est le PVC qui fait le lien logique entre le pod et le stockage physique sous-jacent.

**Comment le cluster gère-t-il la création ou la suppression du stockage sous-jacent ?**

Création : Si un PVC avec storageClassName est demandé, Kubernetes peut provisionner automatiquement un PV via le StorageClass.

Suppression : Selon la politique du PV (Retain, Delete, Recycle), la suppression du PVC peut entraîner la suppression automatique du volume physique ou sa conservation pour récupération ultérieure.

## Ingress et health probe
**À quoi sert un Ingress dans Kubernetes ?**

Un Ingress expose les services Kubernetes à l’extérieur du cluster via HTTP/HTTPS.
Il permet :

De centraliser la gestion des routes et des certificats SSL

De configurer des redirections, des réécritures d’URL, et des règles de routage vers plusieurs services

**Quelle différence y a-t-il entre un Ingress et un Ingress Controller ?**

Ingress : objet Kubernetes déclaratif qui définit les règles de routage.

Ingress Controller : composant actif qui lit ces règles et configure un reverse proxy réel (ex. Nginx, Traefik, HAProxy) pour router le trafic selon les règles définies.

**À quoi sert un health probe dans une architecture de déploiement ?**

Un health probe vérifie la disponibilité et la réactivité d’un pod ou service.

Liveness probe : détecte si le pod est vivant, pour le redémarrer si nécessaire.

Readiness probe : indique si le pod est prêt à recevoir du trafic, afin de gérer le routage via le Service ou l’Ingress.

**Quelle est la relation entre le chemin défini dans l’annotation du probe et les routes réellement exposées par l’application ?**

Le chemin du probe doit correspondre à une route accessible par l’application qui retourne un statut HTTP indiquant la santé (ex. 200 OK).

Si le chemin du probe ne correspond pas à une route valide, Kubernetes considérera le pod comme non prêt ou mort, même si l’application fonctionne.

**Comment mettre en place un chemin de préfixe (ex. /votre_namespace) dans l’Ingress, et quelle configuration doit être ajustée pour que ce chemin soit correctement pris en compte par l’application ?**

1. Dans l’Ingress, définir le préfixe :
```yaml
paths:
  - path: /votre_namespace
    pathType: Prefix
    backend:
      service:
        name: mon-service
        port:
          number: 80
```
2. Dans l’application, adapter les routes internes ou utiliser une réécriture d’URL côté Ingress pour enlever le préfixe avant de router vers le pod.

**Comment le contrôleur d’ingress décide-t-il si un service est “sain” ou non ?**

Il se base sur le readiness probe du pod cible.

Si la probe retourne un code HTTP positif (ex. 200), le service est considéré comme sain et le trafic peut être routé.

Si la probe échoue, le service est retiré de la liste des endpoints disponibles jusqu’à ce qu’il redevienne prêt.