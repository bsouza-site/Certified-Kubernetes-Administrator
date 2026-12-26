# DaemonSet e Labels.  
## DaemonSet.  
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
<div align="center"><img width="228" height="247" alt="image" src="https://github.com/user-attachments/assets/9a4848cd-6a1d-43e1-ae75-d792684b94de" /></div>

Esse mesmo Pod pode ser criado com o comando **`kubectl run label-demo --image=nginx:1.14.2 --port=80 -l app=nginx,ambiente=produção`**  

No Kubernetes, **selector** é um mecanismo usado para encontrar recursos que possuem determinados labels.  

* **Para encontrar o Pod criado na imagem acima, use o comando:** `kubectl get pods --selector ambiente=produção`  
* **Também pode ser utilizado o comando:** `kubectl get pods -l ambiente=produção`

**kubectl label.**  
O comando **`kubectl label`** é usado para visualizar, adicionar, alterar ou remover labels de recursos no Kubernetes via linha de comando, sem precisar editar o YAML manualmente.  

* **Para ver a label do Pod criado**: `kubectl label pods label-demo --list`  
* **Para ver as labels de todos os Pods**: `kubectl label pods --all --list`  
* **Para ver as labels de todos os nodes**: `kubectl label nodes --all --list`  
* **Para adicionar uma label em um Pod**: `kubectl label pods label-demo CKA=v1`  
* **Para alterar a label de um recurso, é necessário usar --overwrite**: `kubectl label pods label-demo CKA=v2.0 --overwrite`  
* **Para remover uma label de um recurso, inclua o sinal negativo (-)**: `kubectl label pods label-demo CKA-`  

As labels (rótulos) são pares de chave/valor universalmente suportados no Kubernetes. Isso significa que elas podem ser aplicadas em absolutamente qualquer recurso ou objeto da API do Kubernetes.  

Todas as definições de objetos no Kubernetes possuem uma seção de metadados (**metadata.labels**), o que permite rotular qualquer elemento dentro do cluster.  

**Mais comandos do kubectl label.**  
Abaixo, outras tarefas que podem ser executadas usando o kubectl label.  

* **Para ver todos os nodes e suas labels**: `kubectl get nodes --show-labels`  
* **Adicionar a label de hostname nos nodes**: `kubectl label nodes HOSTNAME node=HOSTNAME`  
<br>

## Node selector.
O Node Selector (nodeSelector) é a forma mais simples e direta de agendar (schedule) um Pod em um nó específico dentro de um cluster Kubernetes.  

Em termos simples: é como se você colocasse uma etiqueta num servidor do seu cluster e dissesse ao Kubernetes: "_só rode este Pod se o nó tiver essa mesma etiqueta_".  

Para trabalhar com Node Selector, devemos configurar o manifesto de Pod conforme exemplo abaixo:  
<div align="center"><img width="262" height="292" alt="image" src="https://github.com/user-attachments/assets/4218563a-abcc-496f-b2e3-3cdefb1b042c" /></div>

A configuração realizada é o **nodeSelector**, e o campo **node: HOSTNAME** é a label que foi criada nos nodes, podendo ser qualquer outra label existente. Se você adicionar uma label que não existe nos nodes, o Pod irá ficar com status Pending.  

Algumas labels já são fornecidas por padrão pelo Kubernetes, como as labels abaixo:  

* kubernetes.io/hostname=  
* kubernetes.io/os=linux  
* kubernetes.io/arch=amd64  

Abaixo, um exemplo usando a label **kubernetes.io/hostname**  
<div align="center"><img width="338" height="289" alt="image" src="https://github.com/user-attachments/assets/2f017ec0-e8a6-4092-8947-55960f3a6cc8" /></div>

Abaixo, outra forma de exemplo:  

* **Adicione as labels no nodes conforme exemplo**:  
     * `kubectl label nodes NODE1 storage=ssd`  
     * `kubectl label nodes NODE2 disk=hd`  

* **Coloque um node como cordon**: `kubectl cordon NODE1`  
* **Crie um manifesto de Pod, e adicione a label conforme abaixo**:  
<div align="center"><img width="255" height="294" alt="image" src="https://github.com/user-attachments/assets/3c2d9904-ca74-45f2-b654-6f3b88993575" /></div>

Ao aplicar o manifesto acima, o Pod ficará em **Pending**, pois nenhum node com a label **storage: ssd** está disponível para implantação de Pod.  

Após executar **`kubectl uncordon NODE1`** (que é o node que contém a label **storage: ssd**), esse Pod passou a estar em estado **Running**.  

## Variáveis de ambiente.
As variáveis de ambiente são essenciais para configurar aplicações em um cluster Kubernetes. Elas permitem configurações dinâmicas sem alterar o código da aplicação, facilitando a implantação e o escalonamento. No Kubernetes, as variáveis de ambiente podem ser definidas de diversas maneiras, seja em arquivos YAML ou por meio de comandos.  

Ao criar um Pod, você pode definir variáveis de ambiente para os contêineres que serão executados dentro dele. Para definir variáveis de ambiente, inclua o campo **env** ou **envFrom** no arquivo de configuração.  

Os campos **env** e **envFrom** têm efeitos diferentes:  

* **env**: permite definir variáveis de ambiente para um contêiner, especificando um valor diretamente para cada variável que você nomear.  
* **envFrom**: permite definir variáveis de ambiente para um contêiner referenciando um ConfigMap ou um Secret. Ao usar **envFrom**, todos os pares chave-valor no ConfigMap ou Secret referenciado são definidos como variáveis de ambiente para o contêiner. Você também pode especificar uma string de prefixo comum.  

Como laboratório, iremos criar um Pod para MySQL usando variáveis, para isso, crie o arquivo **ms-pod.yaml** com o conteúdo abaixo:
<div align="center"><img width="312" height="442" alt="image" src="https://github.com/user-attachments/assets/3edfaa7d-1205-4c5a-8e7f-a3f01da747e7" /></div>

* **Aplique a configuração**: `kubectl apply -f ms-pod.yaml`  
* **Para ver se as variáveis foram criadas**: `kubectl exec -it mysql -- env`  

Abaixo, as variáveis de ambiente criadas:  
<div align="center"><img width="598" height="193" alt="image" src="https://github.com/user-attachments/assets/5af58536-938e-4a95-8760-7c6dc03cb3b1" /></div>

Apenas como laboratório, é possível acessar esse Pod e visualizar as informações:  

* **Acesse o container**: `kubectl exec -it mysql -- /bin/bash`  
* **Acesse o MySQL**: `mysql -u root -p`  
* **Verifique se a database foi criada**: `show databases;`

## Node Affinity.
No Kubernetes, Node Affinity é uma regra utilizada para controlar em quais Nodes um Pod pode ou deve ser executado. Ela permite definir condições baseadas nas Labels dos Nodes.  

É possível utilizar operadores positivos, como **In** e **Exists**, ou negativos, como **NotIn** e **DoesNotExist**, para definir quais nodes atendem aos critérios de agendamento.  

Dessa forma, podemos dizer ao Kubernetes: "_não quero que este Pod seja executado em Nodes que possuam determinadas características_".  

Em um manifesto de Pod, adicione as linhas de Affinity conforme exemplo abaixo:  
<div align="center"><img width="490" height="365" alt="image" src="https://github.com/user-attachments/assets/14818ac0-b354-42f9-922c-79cf46428fc7" /></div>

Com a configuração de nodeAffinity realizada acima, o Pod será aplicado em qualquer node menos nos nodes que tiveram a label **storage: ssd** devido o operador **NotIn**  

No meu ambiente, eu só tenho os nodes com os labels **storage: ssd** e **storage: hd**. Agora, irei colocar em cordon o node contendo **storage: hd**, para ficar apenas o Node com **storage: ssd** disponível.  

* **Aplique essa configuração**: `kubectl apply -f pod-antiaffinity.yaml`  

Após esses passos, o Pod ficou com estado **Pending**, pois apenas o Node com label **storage: ssd** estava disponível e eu usei o operador **NotIn** para NÃO INCLUIR Pods nesses Nodes.  

Após executar o **`kubectl uncordon`**, o Pod foi implantando com sucesso pois o Node com a label **storage: hd** voltou a estar disponível. Para entender as configurações do NodeAffinity, veja as informações abaixo:  

* **affinity**: define regras estritas sobre em quais nós (nodes) o Pod pode ser agendado no cluster Kubernetes.  
* **nodeAffinity**: especifica que as regras de afinidade ou anti-afinidade serão aplicadas aos nós do cluster.  
* **requiredDuringSchedulingIgnoredDuringExecution**: define uma exigência obrigatória para o agendamento. O Pod só será alocado se o nó atender à condição descrita. O trecho "IgnoredDuringExecution" indica que, se os rótulos do nó mudarem enquanto o Pod já estiver em execução, ele não será expulso.  
* **nodeSelectorTerms** e **matchExpressions**: estabelecem a expressão lógica que avaliará os rótulos (labels) dos nós disponíveis.  

    * **key**: usando **storage**, a regra avaliará a chave de rótulo chamado “storage”.
    * **operator**: usando **NotIn**, é aplicado uma regra de exclusão. O valor do rótulo no nó não pode estar na lista de valores fornecida abaixo.  
    * **values**: o valor especificado na lista de exclusão, nesse caso, “ssd”.

**Tipos de Node Affinity disponíveis.**  
No exemplo acima foi utilizado o requiredDuringScheduling... mas existente outros tipos, abaixo, uma revisão:  

* **requiredDuringSchedulingIgnoredDuringExecution**:   

    * define uma condição obrigatória para que o Pod seja agendado;  
    * se nenhum node atender aos critérios definidos, o Pod ficará em estado Pending;  
    * Se, posteriormente, as características do Node mudarem e ele deixar de atender à regra, o Pod continuará executando nele.  

* **preferredDuringSchedulingIgnoredDuringExecution**:  

    * define uma condição de preferência, mas não obrigatória;  
    * o Kubernetes tentará agendar o Pod em um Node que atenda ao critério;  
    * caso nenhum node atenda à preferência, o Kubernetes poderá executar o Pod em outro node disponível.  

## Pod Affinity.
Pod Affinity é uma regra do Kubernetes que permite dizer: “_Quero que este Pod seja executado próximo de determinados outros Pods_”.  

A diferença principal para Node Affinity é o que você está usando como referência.  

* **Node Affinity**: olha para os labels dos Nodes;  
* **Pod Affinity**: olha para os labels de outros Pods.  

Como exemplo, crie o arquivo **pod-affinity.yaml** com o conteúdo abaixo:  
<div align="center"><img width="495" height="386" alt="image" src="https://github.com/user-attachments/assets/096f1fce-6a04-4783-907d-f702fd8dc028" /></div>

No exemplo acima, a label que deve fazer afinidade é **run: nginx-2**. O campo **topologyKey** define onde a regra se aplica, nesse caso, **kubernetes.io/hostname** indica que vai usar o mesmo node.  

Observe também que para Pod Affinity foi utilizado o campo **labelSelector**, diferentemente do Node Affinity que utilizou o **NodeSelectorTerms**.  

Em um Pod Affinity, o campo **labelSelector** indica quais Pods já existentes no cluster (em execução ou elegíveis) o scheduler deve usar como referência para decidir onde agendar o novo Pod.  

Com a configuração do Pod Affinity, o novo Pod ficou no mesmo node do Pod indicado na configuração de afinidade , e o IP do Pod também ficou bem próximo...  
<div align="center"><img width="1033" height="41" alt="image" src="https://github.com/user-attachments/assets/45b4f099-94b9-41b7-96a8-488a676fef77" /></div>

## Multiple Schedulers.
O Kubernetes vem com um agendador padrão, o **[kube-scheduler](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/)**. Se o agendador padrão não atender às suas necessidades, você pode implementar o seu próprio. Além disso, você pode até executar vários agendadores simultaneamente, juntamente com o agendador padrão, e instruir o Kubernetes sobre qual agendador usar para cada um dos seus pods.  

Veja, na documentação do Kubernetes, como **[configurar vários schedulers](https://kubernetes.io/docs/tasks/extend-kubernetes/configure-multiple-schedulers/).**  
