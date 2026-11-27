# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Maysaloon BILAL**
**Groupe : RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds. `k3d-lab-server-0` est le control-plane : il gère le cluster (API, scheduler, état). `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les workers : ils exécutent les pods.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > 4 conteneurs : un par nœud (image `rancher/k3s`) et un load balancer (`k3d-lab-serverlb`) qui redirige le port 8081 vers le port 80 du cluster et le port 39035 vers l'API (6443). Concrètement, un nœud k3d est un conteneur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Trois objets : un Deployment (`web`), qui a créé un ReplicaSet (`web-68d995574f`), qui a créé un Pod (`web-68d995574f-dxwvn`) où tourne nginx. Le Service `web` (ClusterIP 10.43.67.73, port 80) vient de la commande `kubectl expose`, pas de `create deployment`.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod `web-68d995574f-dxwvn` est passé en `Terminating`, et aussitôt un nouveau pod avec un nom différent (`web-68d995574f-fp9dl`) a été créé : Pending, puis ContainerCreating, puis Running en 5 secondes. Le ReplicaSet doit maintenir 1 pod en vie (état désiré). Il a vu qu'il en manquait un (état réel) et l'a recréé : c'est la boucle de réconciliation.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```

   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
