# Service Account e RBAC Role.
## Service Account.
Um **Service Account** é uma entidade que representa uma identidade para um processo em execução dentro de um pod do Kubernetes. Ele é usado para autenticar um pod com o cluster Kubernetes e conceder permissões ao pod para acessar recursos no cluster.  

Uma conta de serviço é um tipo de conta não humana que, no Kubernetes, fornece uma identidade distinta em um cluster Kubernetes. Pods de aplicativos, componentes do sistema e entidades dentro e fora do cluster podem usar as credenciais de uma ServiceAccount específica para se identificarem como essa ServiceAccount. Essa identidade é útil em diversas situações, incluindo a autenticação no servidor de API ou a implementação de políticas de segurança baseadas em identidade.  

Os principais componentes de um ServiceAccount são:  

* **Token**: cada ServiceAccount é associado a um token de serviço, que é montado automaticamente como um volume no pod. Esse token é usado para autenticação com a API do Kubernetes.  
* **Nome de Serviço**: é um nome que identifica exclusivamente o ServiceAccount dentro de um namespace.  
* **Roles** e **RoleBindings**: os Service Accounts podem ser vinculados a Roles ou ClusterRoles para conceder permissões a recursos no cluster.  

Utilizando o comando **`kubectl describe pod`**, é possível visualizar onde um Service Account foi utilizado em um Pod em dois campos diferentes:  

* **Service Account: default:** nesse caso, o Pod usou o Service Account default;  
* Em **Mounts**, as informações de Service Accounts são:  
    * **/var/run/secrets/kubernetes.io/serviceaccount**: é o diretório dentro do container onde o K8s monta as credenciais da Service Account.  
    * **from kube-api-access-t4kz4**: é o nome do volume que o K8s criou automaticamente. Esse nome é gerado dinamicamente.  
    * **(ro)**: significa Read Only (somente leitura). A aplicação pode ler esses arquivos, mas não pode executá-los.  

Os principais comandos para trabalhar com Service Account são:   

* **Ver as Service Accounts criados**: `kubectl get sa`  
* **Ver uma descrição da Service Account**: `kubectl describe sa`

**Criando um Service Account.**  

* **Para criar uma SA via linha de comando**: `kubectl create sa my-service-account`
* **Para ver a saída do SA em YAML**: `kubectl get sa my-service-account -o yaml`

**Criar um Pod associando a uma Service Account.**  
Nesse momento, irei criar um Pod e associá-lo a essa Service Account criado. Para isso, crie o arquivo **pod-sa.yaml** com o conteúdo abaixo:
<div align="center"><img width="363" height="173" alt="image" src="https://github.com/user-attachments/assets/dea8b64c-16b9-42c9-a7f8-357f5e832d2e" /></div>

O campo **serviceAccountName** indica qual Service Account será utilizado na criação do Pod. Após isso, o Service Account foi incluso no Pod.  
<div align="center"><img width="339" height="80" alt="image" src="https://github.com/user-attachments/assets/842eb982-334c-4d32-a8b3-93da5b08cc8a" /></div>
<br>

### Lab configurando o acesso ao cluster.
Crie um ServiceAccount chamado **lab1510access** que tenha permissões para criar Pods, Deployments, DaemonSets e StatefulSets no namespace **access**, utilizando a Role **role1510**.  

* **Crie o ServiceAccount**: `kubectl create sa lab1510access -n access`  
* **Crie a Role role1510**: `kubectl create role role1510 --verb=create --resource=pods,deployments,ds,sts --namespace=access`  
* **Crie a RoleBinding**: `kubectl create rolebinding rolebinding1510 --role=role1510 --serviceaccount=access:lab1510access --namespace=access`  

⚠️ neste laboratório eu usei Role e RoleBinding, mas esses conceitos serão explicados nos próximos capítulos...  

Agora, no mesmo namespace, crie o Pod **lab1510pod**, que execute o contêiner com a imagem do **busybox**, utilizando o comando **sleep infinity** e o ServiceAccount criado anteriormente (**lab1510access**).  

* **Verifique se esse usuário tem as permissões para criar pods (o resultado deve ser yes):** `kubectl auth can-i create pods --as=system:serviceaccount:access:lab1510access -n access`  
* **Para criar o Pod, crie o arquivo abaixo incluindo a linha serviceAccountName**:  
<div align="center"><img width="321" height="251" alt="image" src="https://github.com/user-attachments/assets/f8b5da10-1784-4cb5-8318-1bdb776d7cf1" /></div>

Execute **`kubectl describe pod lab1510pod -n access`** e verifique o campo **Service Account** se foi utilizado o **ServiceAccount lab1510access**  
<br>

## RBAC Role.
RBAC é um acrônimo para Role-Based Access Control, ou Controle de Acesso Baseado em Funções. É um método de controle de acesso que permite que um administrador defina permissões específicas para usuários e grupos de usuários. Isso significa que os administradores podem controlar quem tem acesso a quais recursos e o que eles podem fazer com esses recursos.  

No Kubernetes é super-importante você entender como funciona o RBAC, pois é através dele que você vai definir as permissões de acesso aos recursos do cluster, como por exemplo, quem pode criar um Pod, um Deployment, um Service, etc.  

Para a sequência do curso, é importante entender os 4 elementos abaixo:  

**Role.**
Uma Role define permissões dentro de um namespace específico, por exemplo, permitir ler pods apenas em um namespace específico. Uma Role sempre define permissões dentro de um namespace; ao criar uma Role, você precisa especificar o namespace ao qual ela pertence.  

No contexto de Roles, dois pontos precisam ser bem entendidos:

* **resources**: define os recursos do Kubernetes aos quais a Role dá acesso, podendo ser Pods, Deployments, Services...  
* **verbs**: define quais operações podem ser realizadas nesses resources, podendo ser get, list, watch, create... entre outras.  

**RoleBinding.**  
Um RoleBinding conecta uma Role a um usuário, grupo ou ServiceAccount. Uma RoleBinding concede as permissões definidas em uma Role a um usuário ou conjunto de usuários.  

**ClusterRole.**  
Um ClusterRole define permissões no cluster inteiro (ou reutilizável em vários namespaces). Os recursos têm nomes diferentes (Role e ClusterRole) porque um objeto do Kubernetes sempre precisa ser ou ter um namespace ou não; não pode ser ambos.  

**ClusterRoleBinding.**  
Um ClusterRoleBinding conecta um ClusterRole a um usuário em todo o cluster.  
<br>

### Criando uma Role.
Crie o arquivo **rbac.yaml** com o conteúdo abaixo:  
<div align="center"><img width="383" height="177" alt="image" src="https://github.com/user-attachments/assets/b760fdf7-9755-4e81-81cb-1f57a96633b9" /></div>

No exemplo acima, o namespace **myns** deve existir, se não existir, crie com o comando **`kubectl create ns myns`**  

Neste exemplo, será criada a Role usando o formato declarativo, que é o formato onde você cria o arquivo de configuração e aplica no cluster.  

Para criar essa mesma Role, mas no formato imperativo, ou seja, via linha de comando, execute **`kubectl create role pod-list-role -n myns --verb=get,watch,list --resource=pods`**  

* **Voltando ao arquivo, aplique a configuração**: `kubectl apply -f rbac.yaml`  
* **Para ver todas as Roles existentes**: `kubectl get roles -A`

Para entender os parâmetros da configuração criada anteriormente:  

* **apiVersion**: versão da API que estamos utilizando para criar a Role.  
* **kind**: tipo do recurso que estamos criando, no caso, uma **Role**.  
* **metadata.name**: nome da nossa Role.  
* **metadata.namespace**: namespace que a nossa Role será criada.  

* **rules**: regras da nossa Role.  
    * **rules.apiGroups**: grupos de recursos que a nossa Role terá acesso, apenas “” (aspas), indica acesso a todos os recursos.  
    * **rules.resources**: recursos que a nossa Role terá acesso.  
    * **rules.verbs**: verbos que a nossa Role terá acesso. Esse campo indica as ações que o usuário pode executar.  

Agora, devemos criar uma RoleBinding. A RoleBinding é um recurso do Kubernetes usado para atribuir as permissões definidas em uma **Role** a um usuário, grupo ou ServiceAccount.

Crie o arquivo **rolebinding.yaml** com o conteúdo abaixo:  
<div align="center"><img width="376" height="252" alt="image" src="https://github.com/user-attachments/assets/8bb0b6d7-de13-43bc-b977-a89671ea6566" /></div>

Essa RoleBinding também pode ser criada via linha de comando, para isso, execute **`kubectl create rolebinding pod-list-binding -n myns --role=pod-list-role --serviceaccount=myns:my-service-account`**  

* **Voltando ao arquivo, aplique a configuração**: `kubectl apply -f rolebinding.yaml`  
* **Para ver todas as RoleBinding existentes**: `kubectl get rolebinding -A`

Para entender os parâmetros da configuração criada anteriormente:  

* **apiVersion**: indica que estamos usando a API de RBAC do Kubernetes.  
* **kind**: indica que o recurso que estamos criando é uma **RoleBinding**.  
* **metadata.name**: é o nome da RoleBinding.  
* **metadata.namespace**: é a namespace que a RoleBinding vai ser criada.  
* **subjects.kind**: significa que o sujeito é uma ServiceAccount.  
* **subjects.name**: nome da Service Account existente.  
* **subjects.namespace**: indica a namespace dessa RoleBinding.  
* **roleref**: indica qual o conjunto de permissões será concedido.  
    * **kind**: indica que a RoleBinding está apontando para uma Role.  
    * **name**: nome da Role que será associada.  

**Agora, crie o Service Account**: `kubectl create sa my-service-account -n myns`  

**kubectl auth**  
O comando **kubectl auth** é usado para verificar e gerenciar questões relacionadas à autorização no Kubernetes, principalmente para descobrir se um usuário ou ServiceAccount tem permissão para executar determinada ação.  

O comando **kubectl auth** tem algumas opções, mas nesse momento irei utilizar o **can-i**. Essa opção verifica se uma ação é permitida para o meu usuário.  

* **Verificar se o usuário do Service Account tem permissão de listar os Pods do namespace myns**: `kubectl auth can-i list pods --as=system:serviceaccount:myns:my-service-account -n myns`  

O comando anterior deve retornar **yes** para os verbos **get**, **list** e **watch** e na namespace **myns**, pois essas permissões foram adicionadas na Role. Usando **create**, o comando vai retornar **no**, porque essa ação não foi permitida na Role.  

**Obs**: O campo **verbs** em uma Role ou ClusterRole define quais ações (operações) podem ser executadas sobre os recursos especificados.  
<br>

### Trabalhando com ClusterRole.
Agora, para trabalhar com ClusterRole, crie o arquivo **clusterrole.yaml** com o conteúdo abaixo:  
<div align="center"><img width="385" height="158" alt="image" src="https://github.com/user-attachments/assets/264fc053-ef70-4ffa-be51-8574ff527bb1" /></div>

* **Aplique a configuração**: `kubectl apply -f clusterrole.yaml`  
* **Para ver todas as ClusterRoles existentes**: `kubectl get clusterrole -A`  

Os parâmetros acima são bem similares com a criação de uma Role, a diferença é o **kind: ClusterRole**  

Da mesma forma que uma Role, uma ClusterRole também pode ser criado no formato imperativo, para isso, execute **`kubectl create clusterrole pod-cluster-role --verb=get,list --resource=pods`**  

Agora, é necessário criar o ClusterRoleBinding. Para isso, crie o arquivo clusterrolebinding.yaml com o conteúdo abaixo:
<div align="center"><img width="375" height="236" alt="image" src="https://github.com/user-attachments/assets/7766cefc-f7b8-4b6a-b795-6f0c52138139" /></div>

* **Aplique a configuração**: `kubectl apply -f clusterrolebinding.yaml`  
* **Para ver todas ClusterRoleBinding existentes**: `kubectl get clusterrolebinding -A`  

Os parâmetros acima também são bem similares a uma RoleBinding, as únicas diferenças são o campo **kind: ClusterRoleBinding** e o último campo que devemos adicionar **apiGroup: rbac.authorization.k8s.io**  

A ClusterRoleBinding acima também pode ser criada com o comando **`kubectl create clusterrolebinding pod-cluster-rolebinding --clusterrole=pod-cluster-role --serviceaccount=myns:my-service-account`**  

Agora, irei utilizar novamente o **`kubectl auth`** para testar as permissões:  

* `kubectl auth can-i get pods --as=system:serviceaccount:myns:my-service-account -n default`  

O comando anterior verificou se o Service Account **my-service-account** tem permissão para fazer **get** em **pods** do namespace **default**. Em qualquer namespace que eu indicar, o resultado será **yes**, pois na ClusterRole eu permiti os verbos **get** e **list** para **Pods**, e uma ClusterRole é uma função para o CLUSTER todo.  

Agora, executando o comando abaixo, para qualquer namespace, o resultado será **no**, pois a minha Service Account não tem permissão nenhuma para criar namespaces em nenhum namespace.  

* `kubectl auth can-i create namespace --as=system:serviceaccount:myns:my-service-account -n myns`

Para permitir a criação de namespaces, volte ao arquivo **clusterrole.yaml** e adicione o recurso **namespace** e o **verb create** conforme exemplo abaixo, e aplique essa configuração:
<div align="center"><img width="391" height="161" alt="image" src="https://github.com/user-attachments/assets/04b990f7-c94f-4078-b3fd-852446637a6b" /></div>

Agora, execute o comando abaixo, o resultado será **yes**, pois eu adicionei a permissão de **create** em **namespaces**.  

* `kubectl auth can-i create namespaces --as=system:serviceaccount:myns:my-service-account`  

⚠️ o trecho **--as=system:serviceaccount:myns:my-service-account** indica em qual identidade você quer simular o comando **kubectl auth**  

* **--as=system**: fará o teste de autorização usando uma identidade do sistema Kubernetes.  
* **serviceaccount**: tipo de identidade.  
* **nyns**: namespace do Service Account.  
* **my-service-account**: nome do Service Account.
<br>

### Criando minha Segunda Role para laboratório.
Neste laboratório, será criado a estrutura **Role** e **RoleBinding** para um Pod listar recursos no cluster Kubernetes... para isso, siga os passos abaixo:  

* **Crie um Pod**: `kubectl run mypod --image=alpine -- sleep 3600`  

Acesse esse Pod com o comando **`kubectl exec -it mypod -- sh`** e execute os passos abaixo:  

* **Instale o curl**: `apk add --update curl`  
* **Armazene em uma variável o token da ServiceAccount associado ao Pod**: `TOKEN=$(cat /run/secrets/kubernetes.io/serviceaccount/token)`  
* **Exiba o seu token**: `echo $TOKEN`  
* **Consulte a API do Kubernetes utilizando o token da ServiceAccount**: `curl -H "Authorization: Bearer $TOKEN" https://kubernetes/api/v1 --insecure`  
* **Tente visualizar Pods no namespace default**: `curl -H "Authorization: Bearer $TOKEN" https://kubernetes/api/v1/namespaces/default/pods --insecure`  

No primeiro **curl**, foi realizado uma consulta no endpoint **/api/v1**. Esse endpoint permite consultar informações sobre os recursos da API Core v1 disponíveis, como, Pods, Services, ConfigMaps, Secrets... entre outras informações.  

O segundo **curl** apresentou o erro **403 Forbidden** pois essa foi uma operação de leitura de Pods, portanto passa pela autorização do RBAC... e nesse caso foi bloqueada.
<br>

**Criando uma Role para listar Pods.**  
Siga os passos abaixo para criar uma Role que liste os Pods:  

* **Crie um Service Account**: `kubectl create sa mysa`  
* **Crie a Role com o comando**: `kubectl create role list-pods --resource=pods --verb=list`  
* **Agora, é necessário criar o RoleBinding**: `kubectl create rolebinding list-pods --role=list-pods --serviceaccount=default:mysa`  

No campo anterior:  

* **-role=list-pods** é a Role criada no passo anterior;  
* **--serviceaccount, default** é o namespace e **mysa** é o Service Account.  

Agora, no manifesto do Pod ou de um Deployment, adicione o campo **serviceAccountName: mysa** (que é o Service Account criado)...  

Agora, acesse o Pod com o comando **`kubectl exec -it mysapod -- sh`** e execute os passos abaixo novamente:  

* **Instale o curl**: `apk add --update curl`  
* **Armazene em uma variável o token da ServiceAccount associado ao Pod**: `TOKEN=$(cat /run/secrets/kubernetes.io/serviceaccount/token)`  
* **Exiba o seu token**: `echo $TOKEN`  
* **Consulte a API do Kubernetes utilizando o token da ServiceAccount**: `curl -H "Authorization: Bearer $TOKEN" https://kubernetes/api/v1 --insecure`  
* **Tente visualizar Pods no namespace default**: `curl -H "Authorization: Bearer $TOKEN" https://kubernetes/api/v1/namespaces/default/pods --insecure`  

Pode perceber que dessa vez, esse segundo **curl** apresentou todas as informações dos Pods no namespace **default**, pois, é para isso que o Service Account foi criado.  

Para criar um **ClusterRole** e **ClusterRoleBinding** para uma Service Account, o processo acima é completamente o mesmo, mas você irá usar **clusterrole** no lugar de **role** e **clusterrolebinding** no lugar de **rolebinding**.  
<br>

### Configurando o RBAC para usuários.

