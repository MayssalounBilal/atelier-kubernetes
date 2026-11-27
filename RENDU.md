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
   > Non, la page « Welcome to nginx! » d'origine est revenue. Le système de fichiers d'un conteneur est éphémère : le nouveau pod créé par le ReplicaSet repart de l'image `nginx` d'origine. La modification faite à la main dans l'ancien conteneur a disparu avec lui.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Un `port-forward` vers un Service s'attache en réalité à un seul pod, choisi au lancement. Quand ce pod est supprimé, le tunnel pointe vers un pod qui n'existe plus et ne bascule pas sur le nouveau. L'erreur n'apparaît dans `/tmp/web.log` qu'au moment où on recharge la page. Il faut relancer le tunnel pour qu'il s'attache au nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` est impératif : il crée une ressource et échoue si elle existe déjà. `kubectl apply` est déclaratif : on lui donne un fichier YAML qui décrit l'état voulu, et il crée la ressource ou la met à jour pour qu'elle corresponde au fichier. On peut le relancer après chaque modification.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` indique au Service vers quels pods envoyer le trafic : ceux qui ont le label correspondant (ici `app: site`). S'il ne correspond à aucun pod, le Service n'a aucun endpoint (`kubectl get endpoints site` est vide), et le trafic n'arrive nulle part : la page ne s'affiche pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```

   ```
   Le scheduler a réparti les 3 pods sur les 3 nœuds, un par nœud : `k3d-lab-agent-0`, `k3d-lab-agent-1` et `k3d-lab-server-0`. Avec k3s, le control-plane peut aussi recevoir des pods. Chaque pod a une IP dans le sous-réseau de son nœud (10.42.0.x, 10.42.1.x, 10.42.2.x). Si un nœud tombe, les 2 autres pods continuent de servir le site.
   
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le nouveau pod (`site-fc576997-pksw4`) était en `ImagePullBackOff` (0/1). La cause est apparue avec `kubectl describe pod`, dans la section Events : l'image `nginx:9.99` n'existe pas, le téléchargement échoue et Kubernetes réessaie en boucle.
    
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Les 3 anciens pods en `nginx:1.28` sont restés `Running`. Avec le rolling update, Kubernetes ne supprime un ancien pod que quand le nouveau est prêt. Comme le pod 9.99 n'est jamais prêt, le remplacement s'est bloqué et le Service a continué à envoyer le trafic aux anciens pods.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://legendary-space-doodle-7v76rpq4w5wj2r65r-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Non, c'est un Deployment normal, comme ceux créés avec kubectl. La seule différence : Portainer a ajouté ses propres labels (`io.portainer.kubernetes.application...`) pour savoir que c'est lui qui l'a créé.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
