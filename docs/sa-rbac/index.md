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




