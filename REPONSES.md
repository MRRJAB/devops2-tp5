# TP5 — Réponses

**Nom Prénom :** Louay Ben Rejeb

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) :

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

Réponse : actions/setup-node remplace Provide Node & npm. Les instructions run remplacent les étapes shell de Jenkins. La publication JUnit n’est pas configurée dans ce workflow : on pourrait générer un rapport XML et le publier avec upload-artifact ou une action de reporting. La machine est un runner Ubuntu fourni par GitHub.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

Réponse : cache: npm conserve le cache des dépendances pour accélérer les exécutions. npm ci installe les versions exactes du package-lock.json sans le modifier, ce qui garantit une installation reproductible.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Réponse : il faut protéger la branche main, imposer les pull requests et rendre obligatoire la réussite du check CI avant toute fusion, sans autoriser le contournement de ces règles.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

Réponse : Le Deployment crée et maintient les pods via un ReplicaSet. Le Service fournit une adresse IP et un nom DNS stables. Le frontend utilise http://strapi:1337 car les adresses IP des pods peuvent changer après leur recréation.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Réponse : Strapi a redémarré trois fois avant de se stabiliser. PostgreSQL est devenu disponible entre-temps. Kubernetes redémarre automatiquement les conteneurs en échec. La readinessProbe empêche le Service de transmettre du trafic à un pod qui ne répond pas encore correctement.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

Réponse : Le pod frontend front-64f979555c-cmxmh a été remplacé automatiquement par front-64f979555c-f2fch. PostgreSQL a également été recréé. Son PVC pgdata-postgres-0 a conservé le même UID. Les six cours ont été conservés grâce au stockage persistant.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Réponse : Un Secret Kubernetes est représenté en Base64, ce qui ne constitue pas un chiffrement. Un Secret commité dans un dépôt public expose les identifiants. Une solution consiste à utiliser Sealed Secrets, SOPS ou un gestionnaire externe de secrets.

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

Réponse : Argo CD applique les manifests selon une approche pull. Il récupère régulièrement l’état désiré depuis GitHub. La CI ne communique pas directement avec Kubernetes et aucune connexion entrante vers notre ordinateur n’est nécessaire.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

Réponse : Après le passage manuel à trois répliques, Argo CD a détecté la dérive et rétabli deux répliques. SelfHeal est utile pour corriger les modifications accidentelles, mais peut être gênant lors des interventions manuelles temporaires.

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

Réponse : L’intervalle de 30 secondes accélère la détection des changements Git pendant le TP. En entreprise, un webhook GitHub peut notifier Argo CD immédiatement après un commit.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

Réponse : Le push sans tag déclenche uniquement la CI. Aucune nouvelle image ne remplace la version déployée. L’intégration continue vérifie le code automatiquement. La livraison continue prépare et publie une version déployable. Le déploiement continu automatise sa mise en service. Dans ce TP, le tag déclenche la livraison, puis Argo CD réalise automatiquement le déploiement.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

Réponse : Le tag v0.3.0 déclenche release.yml. Le job ci exécute le lint et les tests. Le job image construit et publie l’image dans GHCR. Le job livrer modifie kustomization.yaml et pousse un commit sur main. Argo CD détecte ce changement et Kubernetes remplace progressivement les pods. Le commit effectué avec GITHUB_TOKEN ne déclenche pas un nouveau workflow push, afin d’éviter les boucles automatiques.

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

Réponse : Pour v0.3.1, le job ci échoue à cause du test du tri. Les jobs image et livrer sont ignorés grâce aux dépendances needs. Aucun nouvel artefact n’est livré et Kubernetes conserve la version 0.3.0.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

Réponse : Git est la source de vérité. Un rollback effectué uniquement dans Argo CD serait incompatible avec la synchronisation automatique. Git revert permet de modifier durablement l’état désiré et de conserver un historique auditable. Le commit 2af70c1 livre la version 0.3.0 et le commit d12073e restaure la version 0.2.0.

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

Réponse : ImagePullBackOff apparaît lorsque Kubernetes échoue à récupérer une image et espace ses nouvelles tentatives. Un registre privé exige une authentification. Il faut créer un Secret de type kubernetes.io/dockerconfigjson et le référencer avec imagePullSecrets dans le Deployment, sans publier les identifiants dans Git.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

Réponse : Jenkins offre une grande liberté de personnalisation, tandis que GitHub Actions fournit des runners intégrés à GitHub. Ansible permet une automatisation générale des infrastructures, tandis qu’Argo CD maintient automatiquement la conformité du cluster à Git. Docker Compose est simple pour le développement local, tandis que Kubernetes apporte réplication et autoréparation. Nexus centralise plusieurs formats d’artefacts, tandis que GHCR est directement intégré à GitHub. Kustomize convient à notre application car les manifests sont simples et nécessitent surtout des modifications de versions. Helm convient à une installation configurable d’Argo CD grâce à ses charts et valeurs paramétrables.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Réponse : Les tests Playwright peuvent être exécutés dans un environnement de test temporaire après la construction de l’image et avant sa promotion en production. Des tests E2E peuvent également être exécutés après la synchronisation Argo CD pour vérifier le fonctionnement réel de l’application déployée.
