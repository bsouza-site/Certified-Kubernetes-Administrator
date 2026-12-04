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

