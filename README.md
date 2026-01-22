# Mini-rapport TP Kubernetes

Ce document décrit les commandes utilisées pour déployer et gérer un microservice sur Minikube, avec explications et captures d’écran.

## Création du déploiement depuis une image 

```bash
# Check des nodes
kubectl get nodes

# Déploiement
kubectl create deployment javaservice --image=username/javaservice:1.0

# Entrer dans le pod en mode interactif
kubectl exec -it <nom_du_pod> -- /bin/bash
ls
exit
```

### Vérification des pods

Commande :
```bash
kubectl get pods
```
![GetPod](screenshots/Getpods.PNG)


Description :
Affiche la liste des pods dans le cluster, leur statut (Running, Pending, ErrImagePull, etc.) et le nombre de conteneurs prêts. Permet de vérifier si les pods ont démarré correctement.


### Détails d’un pod

Commande :
```bash
kubectl describe pods
```
![DescribePods](screenshots/Describepods.PNG)

Description :
Montre les informations détaillées d’un pod : labels, containers, images, ports, et événements récents.


## Exposer un deployment avec NodePort

Commande :
```bash
kubectl expose deployment myservice --type=NodePort --port=8080
```
![ExposeDeployment](screenshots/ExposeDeployment.PNG)

Description :
Crée un service Kubernetes pour exposer un deployment sur un port accessible depuis l’extérieur du cluster. Permet d’accéder au microservice.

Pour obtenir l’URL accessible depuis le navigateur :
```bash
minikube service myservice --url
```

## Lancer une deuxième instance du deployment

Commandes :
```bash
kubectl scale --replicas=2 deployment/servicejava
kubectl get deployments
kubectl get pods
```

![Instances](screenshots/SecondInstance.PNG)

Description :

- kubectl scale ajuste le nombre de replicas d’un deployment.

- kubectl get deployments vérifie que le déploiement a bien le nombre de replicas souhaité.

- kubectl get pods montre la création des nouveaux pods.


## Exposer le deployment avec LoadBalancer

Commande :
```bash
kubectl expose deployment myservice --type=LoadBalancer --port=8080
```
![ExposeDeployment](screenshots/LoadBalanceRun.PNG)

Description :
Crée un service de type LoadBalancer, qui distribue le trafic entre toutes les instances du deployment. Sur Minikube, il simule un LoadBalancer via NodePort interne.


Pour obtenir l’URL accessible depuis le navigateur :
```bash
minikube service myservice --url
```

## Mettre à jour l’image d’un deployment

Commande :
```bash
kubectl set image deployments/my-deployment my-deployment=dockerHubId/my-image:v2
```
![ExposeDeployment](screenshots/Rollout.PNG)

Description :
Met à jour l’image d’un container dans un deployment existant. Kubernetes recrée les pods avec la nouvelle image.


Vérifier la mise à jour avec :

```bash
kubectl rollout status deployment/my-deployment
kubectl get pods
```

