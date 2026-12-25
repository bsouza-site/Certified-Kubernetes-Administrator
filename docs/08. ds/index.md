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
<br>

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
<br>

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
<div align="center"><img width="645" height="603" alt="image" src="https://github.com/user-attachments/assets/030ebdb5-0536-43fa-80e5-a4110459c83f" /></div>

* **Aplique a configuração**: `kubectl apply -f statefulset.yaml`  
* **Para ver os StatefulSets criados com detalhes**: `kubectl get sts -o wide`  

Um ponto de atenção nesse StatefulSet, é que foi criado apenas um PV, e com isso, apenas 1 Pod iniciou... após isso, para o segundo e terceiro Pods fossem iniciados, eu precisei criar o PV **pv-sts-02** e **pv-sts-03**  
<div align="center"><img width="786" height="64" alt="image" src="https://github.com/user-attachments/assets/1e59712c-a8dc-4fdc-9eac-0b13d5f9dad0" /></div>

Verifique abaixo todas as informações referentes a criação do StatefulSet.

* **apiVersion**: versão da API do Kubernetes usada para criar o recurso;  
* **kind**: define o tipo de objeto do Kubernetes que será criado;
* **metadata.name**: nome do recurso StatefulSet no cluster;  
* **spec.selector.matchLabels**: mapeamento que identifica quais Pods pertencem a este StatefulSet. Deve bater exatamente com as labels do modelo do Pod.  
* **serviceName**: nome do Headless Service associado, responsável pela identidade de rede individual (DNS) dos Pods;  
* **replicas**: quantidade desejada de instâncias (Pods) em execução contínua.;  
* **minReadySeconds**: tempo mínimo em segundos que um Pod recém-criado deve rodar sem falhas para ser considerado pronto;  
* **template.metadata.labels**: rótulos atribuídos aos Pods gerados para vinculação com o selector;  
* **spec.terminationGracePeriodSeconds**: tempo limite dado ao Pod para encerrar seus processos de forma segura (graceful shutdown) antes de ser forçado a parar;  
* **spec.containers.name**: nome do container individual;  
* **spec.containers.image**: imagem Docker/OCI usada para rodar o container;  
* **spec.containers.ports.containerPort**: expõe a porta 80 e em ports.name, usa o nome da porta web;  
* **spec.volumeMounts.name**: mapeia um volume com nome www;  
* **spec.volumeMounts.mountPath**: local dos arquivos dentro do container;  
* **volumeClaimTemplates.metadata.name**: nome base do modelo de volume, nesse caso, www;  
* **volumeClaimTemplates.spec.accessModes**: define o modo de acesso do disco - usando ReadWriteOnce, leitura e escrita por um único nó do cluster por vez;  
* **volumeClaimTemplates.spec.storageClassName**: classe de armazenamento a ser acionada para provisionar o disco dinamicamente, no meu caso, sc eu já tinha criado anteriormente;
* **volumeClaimTemplates.spec.resources.requests.storage**: capacidade de armazenamento requisitada para cada Pod (1G por réplica).  

**O que acontece se eu excluir um Pod do StatefulSet?**  
Ao excluir um Pod gerenciado por um StatefulSet, ocorre o seguinte comportamento:  

* **Recriação automática**: o controlador do StatefulSet percebe que o número de Pods ativos está abaixo da quantidade definida em réplicas e recria o Pod de forma automática para manter o estado desejado;  
* **Manutenção da identidade (DNS e nome)**: o novo Pod é recriado com exatamente o mesmo nome ordinal e hostname do Pod excluído (por exemplo, se você deletar o **web-1**, o novo Pod se chamará **web-1**);  
* **Preservação dos dados**: o volume associado ao Pod (PersistentVolume) não é deletado. O novo Pod é automaticamente reconectado ao mesmo disco de 1Gi, garantindo que os dados não sejam perdidos.
<br>

## Labels e Selectors.
**Labels** são pares de chave/valor que são anexados a objetos como Pods. Os labels destinam-se a especificar atributos identificadores de objetos que sejam significativos e relevantes para os usuários, mas que não impliquem semântica direta para o sistema principal. Os labels podem ser usados para organizar e selecionar subconjuntos de objetos. Eles podem ser atribuídos a objetos no momento da criação e posteriormente adicionados e modificados a qualquer momento. Cada objeto pode ter um conjunto de labels de chave/valor definidos. Cada chave deve ser única para um determinado objeto.

Para exemplo, vou criar o Pod abaixo contendo algumas labels:  

