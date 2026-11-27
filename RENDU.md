# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Maysaloon BILAL**
**Groupe : RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il y a 3 nœuds. `k3d-lab-server-0` est le control-plane, c'est lui qui gère le cluster. `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les workers, ce sont eux qui font tourner les pods.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > On voit 4 conteneurs : un pour chaque nœud, plus un load balancer (`k3d-lab-serverlb`) qui sert de porte d'entrée au cluster. Dans k3d, un nœud est simplement un conteneur Docker dans lequel tourne k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment `web`, qui a créé un ReplicaSet, qui a lui-même créé un Pod avec nginx. Le Service `web`, lui, vient de la commande `kubectl expose`.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod a été supprimé, et un nouveau pod avec un autre nom a été recréé tout de suite. C'est le ReplicaSet qui fait ça : il doit toujours garder 1 pod en marche, donc dès qu'il en manque un, il le recrée.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, la page nginx de base est revenue. Les modifications faites dans un conteneur ne sont pas gardées : le nouveau pod repart de l'image nginx d'origine.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Parce que le `port-forward` est relié à un pod précis. Quand ce pod est supprimé, le tunnel ne mène plus nulle part, il faut le relancer.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` crée une ressource une seule fois, et donne une erreur si elle existe déjà. `apply` part d'un fichier YAML : il crée la ressource ou la met à jour pour qu'elle corresponde au fichier, et on peut le relancer autant de fois qu'on veut.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il indique au Service à quels pods envoyer le trafic, grâce à leurs labels (ici `app: site`). S'il ne trouve aucun pod, le Service n'envoie le trafic nulle part et le site ne s'affiche pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-75775484b-jgsmw   1/1     Running   0          5m44s   10.42.1.6   k3d-lab-agent-0    <none>           <none>
   site-75775484b-t48b9   1/1     Running   0          34s     10.42.2.7   k3d-lab-agent-1    <none>           <none>
   site-75775484b-ztg95   1/1     Running   0          34s     10.42.0.5   k3d-lab-server-0   <none>           <none>
   ```
   > Il y a un pod sur chaque nœud. Kubernetes les a répartis tout seul, donc si un nœud tombe, le site continue de marcher.

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod était en `ImagePullBackOff`. Avec `kubectl describe pod`, on voit dans les Events que l'image `nginx:9.99` n'existe pas.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Kubernetes ne supprime les anciens pods que quand les nouveaux sont prêts. Comme le nouveau pod n'a jamais démarré, les anciens ont continué à faire tourner le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://legendary-space-doodle-7v76rpq4w5wj2r65r-8585.app.github.dev/

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, les deux parlent à l'API server de Kubernetes, sur le control-plane. C'est pour ça que le Deployment `mario` créé dans Portainer se retrouve avec `kubectl get deploy mario`. Portainer a juste ajouté ses propres labels (`io.portainer...`).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
