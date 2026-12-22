# DaemonSet e Labels.
# DaemonSet.
O **DaemonSet** é um objeto que garante que todos os nós do cluster executem uma réplica de um Pod, ou seja, ele garante que todos os nós do cluster executem uma cópia de um Pod.  

O DaemonSet é muito útil para executar Pods que precisam ser executados em todos os nós do cluster, como por exemplo, um Pod que faz o monitoramento de logs, ou um Pod que faz o monitoramento de métricas.  

Alguns casos de uso de DaemonSets são:  

* Execução de agentes de monitoramento, como o Prometheus Node Exporter ou o Fluentd;  
* Execução de um proxy de rede em todos os nós do cluster, como kube-proxy, Weave Net, Calico ou Flannel.  
* Execução de agentes de segurança em cada nó do cluster, como Falco ou Sysdig.  

Portanto, se nosso cluster possuir 3 nós, o DaemonSet vai garantir que todos os nós executem uma réplica do Pod que ele está gerenciando, ou seja, 3 réplicas do Pod.  

Caso adicionemos mais um node ao cluster, o DaemonSet vai garantir que todos os nós executem uma réplica do Pod que ele está gerenciando, ou seja, 4 réplicas do Pod.  

Para iniciar o meu primeiro DaemonSet, crie o arquivo **ds.yaml** com o conteúdo abaixo:  
<div align="center"><img width="563" height="309" alt="image" src="https://github.com/user-attachments/assets/bff0d8b8-8347-44a2-9cfe-6a9b0be66db2" /></div>

* **Aplique essa configuração**: `kubectl apply -f ds.yaml`  
* **Para ver os DaemonSet existentes**: `kubectl get ds`

Os parâmetros da configuração de um DaemonSet são iguais ao de uma criação de um Pod, a única diferença é que o DaemonSet cria os Pods em todos os nodes.

Abaixo, como lembrete, uma explicação de todos os campos:

* **apiVersion**: define a versão da API do Kubernetes usada para criar o objeto;  
* **kind**: especifica o tipo de recurso a ser criado, nesse caso, **DaemonSet**;  
* **metadata.name**: nome exclusivo desse DaemonSet;  
* **spec**: define o comportamento e o estado desejado para o DaemonSet;  
    * **selector**: utilizado pelo Kubernetes para identificar quais Pods pertencem a esse DaemonSet;  
    * **matchLabels**: define uma regra de correspondência por rótulos (labels). Essa label **app: ocs-inventory-agent** instrui o controlador do DaemonSet a gerenciar apenas os Pods que a contenham;  
* **template**: o modelo utilizado pelo DaemonSet para criar e implantar os Pods;   
    * **metadata**: metadados aplicados diretamente a cada Pod criado a partir desse modelo;  
    * **labels**: define os rótulos atribuídos a cada Pod criado. Nesse caso, atribui o rótulo **app: ocs-inventory-agent** ao Pod;  
* **spec**: especificações do Pod em si.  
    * **containers.name**: nome do container;  
    * **containers.image**: nome da imagem de container que será utilizado.  

Após criar esse DaemonSet, um Pod foi criado em cada node do cluster. Mesmo deletando um desses Pods, o DaemonSet cria outro automaticamente.  
<div align="center"><img width="793" height="56" alt="image" src="https://github.com/user-attachments/assets/b55c4739-ab10-44e6-8321-efb3d0957604" /></div>

## StatefulSets.
Os StatefulSets são uma funcionalidade do Kubernetes que gerencia o deployment e o scaling de um conjunto de Pods, fornecendo garantias sobre a ordem de deployment e a singularidade desses Pods.  

Diferente dos Deployments e ReplicaSets que são considerados stateless (sem estado), os StatefulSets são utilizados quando você precisa de mais garantias sobre o deployment e scaling. Eles garantem que os nomes e endereços dos Pods sejam consistentes e estáveis ao longo do tempo.  

**O que é um StatefulSet no Kubernetes?**  
StatefulSet é um tipo de controlador usado para rodar aplicações stateful (com estado persistente), onde:  

* Cada pod tem identidade fixa;  
* Cada pod tem seu próprio volume persistente;  
* A ordem de criação e remoção importa;  
* Nomes e DNS são previsíveis.  

Diferente de Deployments, onde os Pods são descartáveis e idênticos.  

**O que são aplicações Stateful (sem estado) e Stateless (com estado)?**  

* **Stateless (sem estado):** uma aplicação Stateless não precisa guardar informações da requisição anterior para atender a próxima requisição.  
* **Stateful (com estado):** uma aplicação Stateful mantém informações que precisam persistir entre as requisições ou durante a vida do serviço.

### Implantando o primeiro StatefulSet.
Para implantar um StatefulSet, eu preciso (e já tenho) um StorageClass.  
<div align="center"><img width="941" height="41" alt="image" src="https://github.com/user-attachments/assets/ece817d6-06cd-42ff-ac51-2d19c31488cc" /></div>

Agora, crie um arquivo **pv.yaml** com conteúdo abaixo para criar o Persistent Volume.  
<div align="center"><img width="362" height="256" alt="image" src="https://github.com/user-attachments/assets/cb8e885c-aa1e-44d1-94db-d50bd36db7bf" /></div>

* **Aplique a configuração**: `kubectl apply -f pv.yaml`  

Agora, irei usar o modelo da documentação do Kubernetes para iniciar o primeiro **[StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)**.

No início desse mesmo modelo, existe um Service.
<div align="center"><img width="183" height="263" alt="image" src="https://github.com/user-attachments/assets/0003558b-4cde-4194-a47e-6f49661a016c" /></div>

Após os três traços, é iniciado a configuração do StatefulSet.  


