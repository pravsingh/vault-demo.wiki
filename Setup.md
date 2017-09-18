[https://github.com/pravsingh/vault-demo/blob/master/README.md](main documentation) 
lists out detailed steps to configure and launch minikube. This page lists out more steps from the context of client.

# Installing required tools

 refer [https://kubernetes.io/docs/tasks/tools/install-minikube/](MiniKube Install guide) to install minikube, cubectrl & virtualbox.

# start minikube and fetch IP

in case you want to recreate minikube cluster, run below before running minikube start:

minikube delete

minikube start

minikube status

note down the IP from above command or fetch using `minikube ip`.



# start the cluster
./startServices.sh

# verify the minikube pods
Kubectl get po

# setup the client machine to configure vault running inside minikube.

run below commands:
```bash
export VAULT_ADDR=http://`minikube ip`:30200
export VAULT_TOKEN=mysimple-vault-root-token-secret
echo "mysimple-vault-root-token-secret" > ~/.vault-token 
```

make sure you have vault installed on your client machine.

If not, install using:
```bash
brew install vault
```

Now its time to configure the vault:
```bash
vault mount transit
vault write -f transit/keys/mykey
vault read transit/keys/mykey
```
