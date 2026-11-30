\## Déploiement Kubernetes



1\. Créer le namespace et s'y placer :

&#x20;  ```powershell

&#x20;  kubectl apply -f k8s/00-namespace.yaml

&#x20;  kubectl config set-context --current --namespace=sentiment

&#x20;  ```



2\. Créer le Secret (non versionné, choisir un mot de passe alphanumérique) :

&#x20;  ```powershell

&#x20;  $dbpass = "<mot-de-passe>"

&#x20;  kubectl create secret generic db-credentials `

&#x20;    --from-literal=POSTGRES\_USER=sentiment `

&#x20;    --from-literal=POSTGRES\_PASSWORD=$dbpass `

&#x20;    --from-literal=POSTGRES\_DB=sentiment `

&#x20;    --from-literal=DATABASE\_URL="postgresql://sentiment:$dbpass@postgres:5432/sentiment"

&#x20;  ```



3\. Déployer le reste :

&#x20;  ```powershell

&#x20;  kubectl apply -f k8s/

&#x20;  ```

