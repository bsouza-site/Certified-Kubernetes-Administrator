# Helm.
## O que é o Helm e o Chart.

O **Helm** é um gerenciador de pacotes para Kubernetes que facilita a definição, instalação e atualização de aplicações complexas no Kubernetes. Com ele você pode definir no detalhe como a sua aplicação será instalada, quais configurações serão utilizadas e como será feita a atualização da aplicação.  

Um **Chart** é um pacote que contém informações necessárias para criar instâncias de aplicações Kubernetes. É com ele que iremos definir como a nossa aplicação será instalada, quais configurações serão utilizadas e como será feita a atualização da aplicação.  

Um **Chart**, normalmente é composto por um conjunto de arquivos que definem a aplicação, e um conjunto de templates que definem como a aplicação será instalada no Kubernetes.  

**Artifacthub.**  
Neste contexto de Helm e Chart, um portal muito útil é o **[Artifacthub](https://artifacthub.io/)**. O Artifacthub é um site que centraliza pacotes para Kubernetes, como:  

* Helm Charts;  
* Operators;  
* Plugins;  
* etc.  

👉 Pense nele como:  

* App Store do Kubernetes;  
* ou tipo um "Google dos Charts".  
<br>

## Instalando o Helm.  
Verifique a documentação e as formas de instalação na página do **[helm.sh](https://helm.sh/)**.  
Utilizando o script, a instalação é bem simples... siga os passos abaixo para instalação.  

```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
```
<br>

## Relação de comandos do Helm.  
Abaixo, os principais comandos para utilização do Helm:  

* **Instalar uma aplicação a partir de um Chart**: `helm install`  
* **Listar as releases instaladas**: `helm list`  
* **Listar as releases de uma namespace específica**: `helm list -n`  
* **Atualizar uma release instalada**: `helm upgrade`  
* **Desinstalar uma release**: `helm uninstall`  
* **Ver o status de uma release**: `helm status`  
* **Ver todos os detalhes de uma release**: `helm get all`  
* **Ver os valores utilizados em uma release**: `helm get values`  
* **Ver os manifests Kubernetes gerados pelo Helm**: `helm get manifest`  
* **Ver o histórico de alterações de uma release**: `helm history`  
* **Verificar se um Chart está válido**: `helm lint`  
* **Renderizar os templates do Chart localmente**: `helm template`  
* **Empacotar um Chart em um arquivo tgz**: `helm package`  
* **Baixar os arquivos do Chart**: `helm pull bitnami/nginx`  
* **Também baixar os arquivos, mas já baixar descompactado**: `helm pull --untar`  
* **Exibir informações de um Chart**: `helm show all`

**Comandos para usar com repositórios:**  

* **Listar os repositórios adicionados**: `helm repo list`  
* **Adicionar um repositório**: `helm repo add`  
* **Atualiza o índice dos repositórios locais**: `helm repo update`  
* **Remover um repositório**: `helm repo remove`  
* **Gerar ou atualizar o arquivo index.yaml**: `helm repo index`  
* **Pesquisar Charts nos repositórios adicionados**: `helm search repo`  
* **Ver versões de um pacote existentes no repositório**: `helm search repo bitnami/nginx --versions`  
* **Buscar Charts no artifact.hub**: `helm search hub`
<br>

## Gerenciamento de versão com Helm.
No Helm, gerenciamento de versão significa controlar diferentes versões de um Chart e acompanhar as diferentes versões de uma release instalada no Kubernetes.  

Para instalar uma versão específica de um Chart, execute os passos abaixo:  

* **Pesquise os pacotes disponíveis em um repositório**: `helm search repo bitnami/nginx --versions`
<div align="center"><img width="1112" height="231" alt="image" src="https://github.com/user-attachments/assets/b66fec3d-3a13-42bd-ac4d-da6dd3bffa67" /></div>

* **No momento da instalação, devemos selecionar a versão do Chart, e não a versão do pacote**: `helm install nginx bitnami/nginx --version 25.1.1`  

Após isso, toda a estrutura, como **Pod**, **Deployment**, **ReplicaSet** e **Service** foram criados.  

Como eu instalei a versão do Chart **25.1.1**, a imagem do NGINX utilizada foi a **1.31.4**. Com isso, segue abaixo o Chart instalado  
<div align="center"><img width="1117" height="39" alt="image" src="https://github.com/user-attachments/assets/57f29c51-c26b-4075-aa39-8d5453c387c2" /></div>
<br>

**Atualizando o Chart.**  
O Chart anterior foi instalado, porém, ele não é o Chart mais atual e a imagem do NGINX também não é a mais atual.  

Nos passos abaixo, para formar um “histórico”, irei atualizar o Chart duas vezes.  

* **Primeira atualização Chart**: `helm upgrade nginx bitnami/nginx --version 25.1.5`  
* **Segunda atualização Chart**: `helm upgrade nginx bitnami/nginx --version 25.1.9`  

Após isso, utilizando o comando **`helm history nginx`**, é possível visualizar o histórico de alterações:  
<img width="1021" height="79" alt="image" src="https://github.com/user-attachments/assets/c213d876-a39b-49cf-8ccb-1e74ea65c5d3" />

**Realizando um rollback.**  
Caso queira voltar para alguma versão anterior, execute o comando **helm rollback nginx 2**, onde **2** é o número da versão.  

Nesse ponto, o Helm reverte toda a configuração para a revisão 2, mas, tecnicamente, ele não volta para a revisão **2**. Nesse processo, o Helm vai criar uma nova revisão, que nesse caso, é a revisão **4**.
<div align="center"><img width="1026" height="100" alt="image" src="https://github.com/user-attachments/assets/5f1c9553-d6da-4f60-be4d-e050aa321871" /></div>

## Criando um template a partir de um Helm Chart.
O comando **`helm template`** pode ser usado para gravar a configuração de um Helm Chart em um arquivo YAML, sem implantar os recursos no cluster.  

Isso permite gerar um arquivo YAML, possibilitando a instalação da aplicação usando **`kubectl apply`** e, ao mesmo tempo, aproveitando os parâmetros do Helm Chart e possivelmente fazendo customizações na aplicação.  

Como primeiro teste, irei usar como exemplo um Chart do ArgoCD... para isso, realize os passos abaixo:  

* **Adicione repositório**: `helm repo add argo https://argoproj.github.io/argo-helm`  
* **Atualize os repositórios**: `helm repo update`  
* **Encontre o Chart do Argo**: `helm search repo argo/argo-cd`  
* **Para criar o template**: `helm template my-argo-cd argo/argo-cd --version 10.7.2 > argo-cd.yaml`

Usando o **helm template**, é possível passar alguns parâmetros:  

* **--namespace**: define o namespace onde os recursos serão considerados.  
* **--version**: define qual versão do Helm Chart você quer utilizar.  
* **--set**: permite alterar valores do values.yaml diretamente pela linha de comando, como por exemplo, **--set crds.install=false**  

**values.yaml**  
values.yaml
O **values.yaml** é um dos arquivos mais importantes de um Helm Chart. Ele serve para definir os valores/configurações que serão utilizados pelos templates do Chart.  

Utilizando o comando **`helm show values argo/argo-cd > values.yaml`**, devemos gerar o arquivo values.yaml.  

Apenas como exemplo, pesquise pela porta **30080**, e nesse bloco de configuração, altere o campo **ClusterIP** no arquivo **values.yaml** para **NodePort**.  

Agora, execute o comando **`helm template my-argo-cd argo/argo-cd -f values.yaml > argo-cd.yaml`** para renderizar o Helm Chart em YAML.  

Após isso, é possível implantar o ArgoCD usando esse template **argo-cd.yaml** com o comando **`kubectl apply`**.  
<div align="center"><img width="572" height="268" alt="image" src="https://github.com/user-attachments/assets/e6d76b0b-232b-4e34-b0d0-75596c6ac49a" /></div>

O ArgoCD foi implantado. A porta padrão do ArgoCD com isso tipo de implantação é **30080**.  

Para descobrir a senha, execute **`kubectl get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d`** e acesse o ArgoCD com o usuário **admin**.  
