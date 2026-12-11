# Namespaces e Multipods.
## Namespaces.
No Kubernetes, Namespaces são um mecanismo de isolamento lógico dentro de um mesmo cluster, usados para organizar, segregar e controlar recursos.  

Eles não criam clusters separados, mas dividem um cluster grande em “ambientes” independentes do ponto de vista lógico.  

**Quando usar vários namespaces?**  
Os namespaces são projetados para uso em ambientes com muitos usuários distribuídos em várias equipes ou projetos. Para clusters com alguns ou dezenas de usuários, você não precisa criar ou se preocupar com namespaces. Comece a usar namespaces quando precisar dos recursos que eles oferecem.  

Os namespaces definem um escopo para os nomes. Os nomes dos recursos precisam ser únicos dentro de um namespace, mas não entre namespaces diferentes. Os namespaces não podem ser aninhados uns dentro dos outros e cada recurso do Kubernetes só pode pertencer a um namespace.  
Os namespaces são uma forma de dividir os recursos do cluster entre vários usuários (através de **[quotas de recursos](https://kubernetes.io/docs/concepts/policy/resource-quotas/)**).

Não é necessário usar vários namespaces para separar recursos ligeiramente diferentes, como versões diferentes do mesmo software: use **[labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)** para distinguir recursos dentro do mesmo namespace.  

**Namespaces iniciais.**  
O Kubernetes começa com quatro namespaces iniciais:  

* **default**: o Kubernetes inclui esse namespace para que você possa começar a usar seu novo cluster sem precisar criar um namespace primeiro.  
* **kube-node-lease**: este namespace contém objetos **[Lease](https://kubernetes.io/docs/concepts/architecture/leases/)** associados a cada nó. Os leases de nó permitem que o kubelet envie **[heartbeats](https://kubernetes.io/docs/concepts/architecture/nodes/#node-heartbeats)** para que o Control Plane possa detectar falhas no nó.  

* **kube-public**: este namespace é legível por todos os clientes (incluindo os não autenticados). Ele é reservado principalmente para uso em clusters, caso alguns recursos precisem ser visíveis e legíveis publicamente em todo o cluster. O aspecto público deste espaço de nomes é apenas uma convenção, não um requisito.  
* **kube-system**: o namespace para objetos criados pelo sistema Kubernetes.

**Trabalhando com namespaces.**  
Abaixo, os principais comandos para trabalhar com namespaces:  

* **Ver os namespaces existentes**: `kubectl get namespace`  
* **Ver um namespace no formato YAML**: `kubectl get ns default -o yaml`  
* **Criar um namespace**: `kubectl create namespace`  
* **Ver uma descrição do namespace**: `kubectl describe namespace`  
* **Deletar um namespace**: `kubectl delete namespace`  
* **Ver as labels de um namespace**: `kubectl get ns --show-labels`  
* **Definir um namespace como padrão no contexto atual (útil para trocar de namespace)**: `kubectl config set-context --current --namespace=`  
* **Ver o contexto atual (incluindo o namespace atual)**: `kubectl config get-contexts`

Um namespace pode ser abreviado com **ns**.

**Criando um namespace.**  
Para criar um namespace em um modo imperativo, execute **`kubectl create namespace`**  

Para criar um namespace em um modo declarativo, crie um arquivo YAML **namespace.yaml** com o conteúdo abaixo:  
<div align="center"><img width="384" height="79" alt="image" src="https://github.com/user-attachments/assets/c57013e2-52f5-4981-80ae-4d96c2b712e0" /></div>

**Criando mais de um namespace.**  
É possível criar vários namespaces (ou outros recursos) usando o mesmo arquivo, para isso, devemos apenas separar cada entrada de configuração com **---** (três traços), conforme exemplo abaixo:  
<div align="center"><img width="199" height="194" alt="image" src="https://github.com/user-attachments/assets/e45f2ced-f1f7-4fa7-bdc3-4b87bfbc360e" /></div>

* **Para apenas validar a configuração, sem necessariamente aplicar, execute**: `kubectl apply --dry-run=client --validate=true -f namespace.yaml`  
<br>

**kubectl api-resources**  
O comando **`kubectl api-resources`** é um comando muito interessante para visualizar informações dos recursos do Kubernetes. Esse comando imprime os recursos da API suportados no servidor Kubernetes.  
<div align="center"><img width="955" height="123" alt="image" src="https://github.com/user-attachments/assets/6f61f0ce-5c34-45e8-a8fc-550e939f697f" /></div>

A saída do comando **`kubectl api-resources`** apresenta as seguintes informações:  

* **NAME**: nome do recurso na API do K8s. É usado em comandos **`kubectl get`**.  
* **SHORTNAMES**: abreviações aceitas pelo **`kubectl`**.  
* **APIVERSION**: grupo e versão da API onde o recurso está definido.  
* **NAMESPACED**: indica se o recurso pertence a um namespace (**true**) ou é global (**false**).  
* **KIND**: nome do tipo do objeto usado nos arquivos YAML.  
<br>

**kubectl config view**  
O comando **`kubectl config view`** é utilizado para exibir a configuração do Kubernetes (kubeconfig) que o kubectl está utilizando. Esse arquivo contém todas as informações necessárias para que o cliente se conecte a um ou mais clusters Kubernetes.  

Normalmente ele o arquivo **~/.kube/config** ou o arquivo definido na variável de ambiente **KUBECONFIG**. Abaixo, os principais comandos do **kubectl config**:  

* **Ver apenas o contexto atual**: `kubectl config current-context`  
* **Mostrar apenas configurações do cluster atual**: `kubectl config view --minify`  
* **Exibe as informações sem esconder os certificados**: `kubectl config view --raw`  
<br>

**kubectl explain**  
O comando **`kubectl explain`** é basicamente a documentação embutida do Kubernetes direto no terminal. Ele mostra quais campos existem em um recurso (Deployment, Pod, Service etc.), os tipos e o que cada um faz.  

* **Para ver a documentação de um Pod**: `kubectl explain pod`  

Inclusive, é possível visualizar a documentação de itens dentro de um recurso, como por exemplo: **`kubectl explain pod.spec.containers.resources.limits`**  

Outro exemplo seria **`kubectl explain pod.spec.containers.command`** para ver o parâmetro **command** em um Pod.  

Para ver a documentação inteira da estrutura de um recurso, use a flag **--recursive**  

## MultiPods.
Pods são projetados para suportar múltiplos processos cooperativos (na forma de containers) que constituem uma unidade de serviço coesa. Os containers em um Pod são automaticamente alocados e agendados juntos na mesma máquina física ou virtual do cluster. Eles podem compartilhar recursos e dependências, comunicar-se entre si e coordenar o momento e a forma como são encerrados.  

Os Pods em um cluster Kubernetes são utilizados de duas maneiras principais:  

* **Pods que executam um único container**: o modelo “um container por Pod” é o caso de uso mais comum no Kubernetes; nesse cenário, pode-se considerar o Pod como um invólucro em torno de um único container, sendo que o Kubernetes gerencia os Pods em vez de gerenciar os containers diretamente.  

* **Pods que executam múltiplos containers que precisam trabalhar em conjunto**: um Pod pode encapsular uma aplicação composta por vários containers alocados no mesmo local, que são fortemente acoplados e precisam compartilhar recursos. Esses containers formam uma unidade de serviço coesa - por exemplo, um container que disponibiliza ao público dados armazenados em um volume compartilhado, enquanto um container **[sidecar](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)** separado atualiza ou renova esses arquivos. O Pod agrupa esses containers, recursos de armazenamento e uma identidade de rede efêmera em uma única unidade.

### Criando um multipod.
Nesse momento, será criado um Pod com dois containers. Crie o arquivo **multipod.yaml** com o conteúdo abaixo:  
<div align="center"><img width="644" height="256" alt="image" src="https://github.com/user-attachments/assets/3d9b0489-35ff-4a97-8c7e-87640f9310c5" /></div>

* **Aplique a configuração**: `kubectl apply -f multipod.yaml`  

Utilizando o comando **`kubectl describe pod multipod`**, é possível visualizar informações dos containers no campo **Containers**.  
<div align="center"><img width="1057" height="516" alt="image" src="https://github.com/user-attachments/assets/ab85013d-358a-4229-beb5-403d1b6ab99d" /></div>

## Sidecar container.
No Kubernetes, um Sidecar Container é um container que roda dentro do mesmo Pod que o container principal, ajudando-o com alguma função complementar.  

Para criar um Pod no formato Sidecar Container, crie o arquivo **sidecar.yaml** com o conteúdo abaixo:  
<div align="center"><img width="564" height="359" alt="image" src="https://github.com/user-attachments/assets/b6619c8a-3398-4e59-881f-36b194fdb632" /></div>

Este manifesto define um Pod chamado **sidecar** que implementa o padrão Sidecar, onde dois containers compartilham o mesmo volume temporário para trocar informações.  

* **Armazenamento compartilhado (volumes)**: cria um volume emptyDir chamado **cache-volume** com limite de 500Mi. Esse volume existe enquanto o Pod estiver rodando e é compartilhado entre os dois containers.  
* **test-container-1 (busybox)**: atua como container auxiliar. Ele escreve a mensagem “CKA 2026” dentro do arquivo index.html no diretório /messages (que está apontando para o cache-volume).  
* **test-container-2 (nginx)**: atua como a aplicação principal. Ele monta o mesmo cache-volume na sua pasta padrão de arquivos web (/usr/share/nginx/html), permitindo que o servidor nginx sirva o arquivo index.html criado pelo primeiro container.  

Após isso, execute o comando abaixo no container do nginx para ler as informações escritas no diretório do nginx.

* `kubectl exec -it sidecar -c test-container-2 -- cat /usr/share/nginx/html/index.html`  

### Configurando o registro de aplicativos.
No exemplo abaixo, será criado um Pod contendo dois containers, onde o Pod **busydate** irá gravar a data e a hora em um arquivo de log a cada 60 segundos e o Pod **nginx** irá fornecer essas informações pelo diretório /usr/share/nginx/html...
<div align="center"><img width="624" height="406" alt="image" src="https://github.com/user-attachments/assets/f330bda9-9ce0-464b-ac4a-eb53f3c55530" /></div>

* **Aplique a configuração**: `kubectl apply -f pod.yaml`  

Para ver os dados sendo gravados no diretório do nginx, execute **`kubectl exec exam2-task3 -c nginx -- cat /usr/share/nginx/html/date.log`**  
<div align="center"><img width="674" height="36" alt="image" src="https://github.com/user-attachments/assets/a6d2b5ec-1bb5-469d-9086-91420f7eebd8" /></div>

