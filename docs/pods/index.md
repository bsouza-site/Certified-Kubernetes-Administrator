# Criação de pods e upgrade do Master.
## Pods.
Um Pod no Kubernetes é a menor unidade de execução, um grupo lógico de um ou mais containers (como Docker) que compartilham recursos como rede (um IP único) e armazenamento, rodando juntos no mesmo nó para facilitar a comunicação e o gerenciamento. É a abstração fundamental para rodar aplicações, e o Kubernetes gerencia esses pods, criando réplicas e substituindo falhas automaticamente para garantir a resiliência e escalabilidade do aplicativo.

A saída do comando **`kubectl get pods`** apresenta as informações abaixo:  
<div align="center"><img width="628" height="118" alt="image" src="https://github.com/user-attachments/assets/6142e843-f6d3-4865-ba6e-3c6a01e8385f" /></div>

Os campos acima indicam:  

* **nginx-deployment**: o deployment em execução;  
* **6ff797d4c9**: é o hash do ReplicaSet. Esse valor é um hash gerado automaticamente pelo Kubernetes;  
* **7gznp**: sufixo único do Pod. É um identificador aleatório para diferenciar Pods do mesmo ReplicaSet.  

Ao executar o comando **`kubectl get pods -o wide`**, são apresentadas informações adicionais dos pods.  
<div align="center"><img width="930" height="117" alt="image" src="https://github.com/user-attachments/assets/d7af1368-f8d5-4eef-906c-4fe02121706e" /></div>

As informações acima indicam:  

* **NAME**: nome do Pod. É o identificador único dentro do namespace;  
* **READY**: quantos containers estão prontos e o total de containers;  
* **STATUS**: estado atual do Pod. Os principais estados podem ser:  
    * **Running**: rodando normalmente;  
    * **Pending**: aguardando agendamento;  
    * **CrashLoopBackOff**: falhando e reiniciando;  
    * **Completed**: finalizado com sucesso.  
<br>

* **RESTARTS**: quantas vezes os containers reiniciaram;  
* **AGE**: tempo desde a criação do Pod;  
* **IP**: IP interno do Pod;  
* **NODE**: node em que o Pod está executando;  
* **NOMINATED NODE**: node “pré-selecionado” pelo scheduler;  
* **READINESS GATES**: condições extras para considerar o Pod pronto.  
<br>

**Utilizando kubectl get pods.**  
Abaixo, os principais comandos para trabalhar com pods no Kubernetes.  

* **Ver os pods existentes no namespace atual**: `kubectl get pods`  
* **Ver os pods existentes em todos os namespaces**: `kubectl get pods -A`  
* **Filtrar os Pods por uma label específica**: `kubectl get pods -l (--selector)`  
* **Ver mais detalhes de um pod**: `kubectl get pods -A -o wide`  
* **Ver a saída dos Pods apresentando apenas o nome**: `kubectl get pods -o name`  
* **Ficar acompanhando os pods na tela**: `kubectl get pods -A -w (--watch)`  
* **Ver a saída de um pod em formato YAML**: `kubectl get pods nginx -o yaml`  
* **Ver os pods de uma namespace específica**: `kubectl get pods -n kube-system`  
* **Ver mais informações do comando**: `kubectl get pods -h`  
* **Buscar todas as informações em todos os namespaces**: `kubectl get all -A`  
<br>

**kubectl logs**  
O **`kubectl logs`** é o comando do Kubernetes usado para visualizar os logs gerados por containers que rodam dentro de Pods. Ele é essencial para debug de aplicações, análise de erros e verificação de comportamento em tempo real.  

* **Para ver o log de um pod do NGINX (exemplo), execute**: `kubectl logs nginx`  
* **Para ficar acompanhando os logs na tela**: `kubectl logs nginx -f (--follow)`  
* **Para ver os logs de um container específico**: `kubectl logs nginx -c (--container)`  
<br>

**kubectl events**  
O comando **`kubectl events`** é uma ferramenta da linha de comando do Kubernetes usada para listar e monitorar os eventos do cluster.  

Eventos são registros de coisas que aconteceram no cluster - como a criação de um Pod, a falha ao baixar uma imagem, a reinicialização de um container ou a falta de recursos para agendar um processo. Eles funcionam como o “diário de bordo” do Kubernetes. Abaixo, algumas opções do comando kubectl events:

* **Listar eventos de todos os namespaces**: `kubectl events -A`  
* **Acompanhar os eventos em tempo real**: `kubectl events -w (--watch)`  
* **Ver apenas avisos e erros**: `kubectl events --types=Normal,Warning`  
* **Ver eventos de um Pod**: `kubectl events pod`  
<br>

### Criando o primeiro Pod.
O **`kubectl run`** é um comando do Kubernetes usado para criar e executar rapidamente um Pod (ou, em versões antigas, outros recursos) a partir de uma imagem de container.  

Hoje ele é mais usado para testes rápidos, debug e execuções pontuais, não para workloads permanentes.  

* **Para criar um pod com nginx**: `kubectl run --image nginx --port 80 nginx`
    * O parâmetro **--image** informa qual imagem será utilizada;
    * O parâmetro **--port** expõe a porta 80.  

Também é possível adicionar labels com o parâmetro **--label**, como por exemplo: `--labels= "app=hazelcast,env=prod"`  
<br>

**kubectl edit**  
O **`kubectl edit`** é um comando do Kubernetes usado para editar um recurso diretamente no cluster, abrindo o manifesto dele em um editor de texto (normalmente o **vi**, a menos que você configure outro).  

Utilizando o comando **`kubectl edit`**, você edita o arquivo YAML do recurso em tempo real, e quando salva, o Kubernetes aplica as mudanças imediatamente.  

* **Para editar um pod, execute**: `kubectl edit pod nginx-4`  
* **Para editar deployment, execute**: `kubectl edit deployment nginx-deployment`

⚠️ para Pods, o **`kubectl edit`** funciona de forma parcial. Como os Pods são imutáveis, O Kubernetes permite alterar apenas metadados e poucos campos específicos diretamente em um Pod ativo, como:  

* **Metadados**: metadata.labels e metadata.annotations;  
* **Contêineres**: a imagem de um contêiner (spec.containers[*].image) ou de um initContainer;  
* **Ciclo de vida**: o tempo de encerramento (spec.activeDeadlineSeconds) ou tolerâncias (spec.tolerations, apenas para adicionar novas).  

Para outros recursos, como Deployments, Services, ConfigMaps e Secrets, o kubectl edit funciona muito bem pois esses recursos foram projetados para serem atualizados dinamicamente.  
<br>

**kubectl delete**  
O comando **`kubectl delete`** deleta recursos no Kubernetes.  

* **Para deletar um pod, execute**: `kubectl delete pods nginx`  
* **Forçar a remoção do pod**: `kubectl delete pod nginx --grace-period=0 --force`  
* **kubectl delete -f (--filename):** remove recursos usando o mesmo arquivo de manifesto usado para criar o recurso.
<br>

**kubectl exec**  
O **`kubectl exec`** é um comando do Kubernetes usado para executar comandos dentro de um container que já está rodando em um Pod. Ele é muito utilizado para debug, troubleshooting e inspeção de aplicações em execução.  

**Para acessar um pod com o bash, execute**: `kubectl exec -ti nginx -- bash`  

* O parâmetro **t (tty)** faz com que o shell se comporte como um terminal real.  
* O parâmetro **i** mantém a entrada padrão aberta e permite digitar comandos e enviar input para o container (ou pod).  
* Esse **-- bash** é o comando que será executado, tudo após **--** são comandos...  
<br>

**kubectl cp**  
O comando **`kubectl cp`** é utilizado para copiar arquivos para um container e do container para o host local, para isso, utilize os comandos abaixo:  

* **Copiar o arquivo do host local para o container**: `kubectl cp index.html testes/nginx:/usr/share/nginx/html`  
* **Copiar do container para o host local**: `kubectl cp testes/nginx:/usr/share/nginx/html/index.html ./index.html`
<br>

### Agendamento manual.
Utilizando o parâmetro **nodeName** no arquivo de manifesto de um Pod, é possível informar um node para implantar um Pod. Abaixo, um exemplo do uso do **nodeName**  
<div align="center"><img width="211" height="207" alt="image" src="https://github.com/user-attachments/assets/0102b517-e1ef-44a1-8d58-dd294b3023f0" /></div>
<br>

### Criando um Pod estático.
No arquivo **/var/lib/kubelet/config.yaml** existe o parâmetro **staticPodPath**.  

Essa configuração do kubelet define o diretório onde ficam os arquivos de manifesto dos Pods estáticos. Geralmente esse diretório é o **/etc/kubernetes/manifests**.  

Quando um arquivo YAML é adicionado em /etc/kubernetes/manifests, o Kubernetes aplica a configuração automaticamente.  

Como exemplo, crie o arquivo **pod-estatico.yaml** com o conteúdo abaixo no diretório /etc/kubernetes/manifests:  
<div align="center"><img width="223" height="152" alt="image" src="https://github.com/user-attachments/assets/3f60a573-ed21-4c2d-877a-aab21637bef3" /></div>

* **Ou crie via linha de comando**: `kubectl run pod-estatico --image=nginx --dry-run=client -o yaml > pod-estatico.yaml`
<div align="center"><img width="555" height="37" alt="image" src="https://github.com/user-attachments/assets/c6f60e1b-853b-4135-a2b6-e7e1c4ae4823" /></div>

Conforme imagem acima, o pod estático foi criado mesmo sem executar o apply. Esse processo pode ser realizado em todos os nodes.  

Para identificar um Pod estático, o Pod sempre termina o nome com o nome do node em que foi implantado, como por exemplo, **pod-estatico-controlplane**  
<br>

### init containers.
Um init container (contêiner de inicialização) é um contêiner especial no Kubernetes que roda e termina antes dos contêineres principais da aplicação começarem em um Pod.  

As principais características dos init containers são:  

* **Execução sequencial**: eles rodam um de cada vez, na ordem exata definida no arquivo YAML;  
* **Obrigados a ter sucesso**: o contêiner principal só inicia se o init container terminar com sucesso (código de saída 0). Se falhar, o Kubernetes reinicia o init container até que ele funcione;  
* **Imagens separadas**: podem usar imagens e ferramentas diferentes dos contêineres principais (por exemplo, usar busybox para baixar algo).  

Para criar um Pod com init containers, crie o arquivo **init.yaml** com o conteúdo abaixo:  
<div align="center"><img width="617" height="312" alt="image" src="https://github.com/user-attachments/assets/32457d6a-f03a-4efa-aa85-ce7f283e7da1" /></div>

* **Aplique a configuração**: `kubectl apply -f init.yaml`  

Após aplicar a configuração, o Pod irá aguardar os dois containers que foram criados em initContainers serem iniciados, para iniciar o Pod propriamente.  
<div align="center"><img width="468" height="36" alt="image" src="https://github.com/user-attachments/assets/1b982436-6c8e-447b-b2f6-91e058828cde" /></div>
<br>

### Saída JSONPath.
O JSONPath é uma linguagem de consulta usada para selecionar e filtrar dados JSON. É particularmente útil ao trabalhar com recursos do Kubernetes, permitindo extrair campos específicos de objetos JSON complexos.  

Ao lidar com centenas de nós e milhares de pods, deployments e conjuntos de réplicas, a saída padrão do JSONPath no kubectl pode se tornar excessiva. O JSONPath oferece uma maneira de filtrar, extrair e apresentar apenas os dados necessários. 

Uma maneira fácil de iniciar com JSONPath é, primeiro, filtre os dados no formato **JSON**, como **`kubectl get node cluster1-worker2 -o json`**, depois, vá observando cada campo dentro da saída desse comando, como por exemplo:  

**`kubectl get node cluster1-worker2 -o jsonpath='{.status.nodeInfo.systemUUID}'`**  

O comando acima irá apresentar o **systemUUID** do node **cluster1-worker2**. Na saída em JSON, essas informações estão cada campo dentro do outro, como, **status > nodeInfo > systemUUID**  

Abaixo, alguns exemplos da utilização do JSONPath considerando que eu tenho o pod **web**  

* **Ver o IP do Pod**: `kubectl get pod web -o jsonpath='{.status.podIP}'`  
* **Ver o status do Pod**: `kubectl get pod web -o jsonpath='{.status.phase}'`  
* **Ver o nome do Pod**: `kubectl get pod web -o jsonpath='{.metadata.name}'`  
* **Ver o namespace do Pod**: `-o jsonpath='{.metadata.namespace}'`  
* **Ver o nome de um Deployment**: `kubectl get deploy web -o jsonpath='{.metadata.name}'`  
* **Ver o número de replicas de um Deployment**: `kubectl get deploy web -o jsonpath='{.spec.replicas}'`  

**Usando items[*]**  
O items[*] é utilizado no JSONPath para percorrer todos os elementos de uma lista (array) chamada **items**. Nos itens acima, todas as consultas retornavam uma resposta só, como nome do Pod, Status do Pod, nome do Deployment...

Entretanto, quando utilizamos comandos como **`kubectl get pods -o json`**, a resposta pode conter vários objetos dentro de uma lista chamada **items**.  

Nesse cenário, podemos utilizar o **items[*]** para percorrer todos os elementos dessa lista e acessar as informações desejadas de cada objeto. Veja abaixo alguns exemplos:  

* **Ver os nomes dos Nodes em um cluster**: `kubectl get nodes -o jsonpath='{.items[*].metadata.name}'`  
* **Para ver as informações com quebra de linha, é usado um formato um pouco diferente**: `kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'`  
* **Ver a versão do Kubelet**: `kubectl get nodes -o jsonpath='{.items[*].status.nodeInfo.kubeletVersion}'`  

Esses são apenas alguns exemplos, pois utilizando jsonpath, é possível visualizar milhares de informações, incluindo informações de Pods, Deployments, ReplicaSets, DaemonSets, Services, entre outros...  
<br>

### Commands e Arguments no Kubernetes.
No Kubernetes, os campos **command** e **args** são utilizados para definir qual processo será executado dentro de um container e quais parâmetros serão passados para esse processo. Eles são configurados na definição de um Pod, dentro de **spec.containers**.  

Abaixo, um breve resumo:  

* **command**: define o comando ou o executável que será iniciado no container;  
* **args**: define os argumentos que serão passados para o comando.  

Você pode criar um Pod já incluindo os comandos e argumentos com o comando **`kubectl run pod-exemplo --image=busybox -- sleep 3600`**, onde tudo após **--** será comandos e argumentos.  

Em um arquivo de manifesto, esse Pod ficará da seguinte forma:  
<div align="center"><img width="211" height="255" alt="image" src="https://github.com/user-attachments/assets/7c4756c7-2ef2-4460-95a4-5283d980bfdf" /></div>
<br>

## Atualização do cluster com kubeadm.
Nesta etapa, será atualizado o cluster Kubernetes. No meu caso, estou usando a versão **1.35.6** e irei atualizar para a versão **1.36**. Veja mais detalhes em **[atualizando clusters kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)**  

O recomendado é iniciar pelo Control plane. Procure na documentação o campo **[upgrading control plane nodes](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/#call-kubeadm-upgrade)** para mais detalhes.  

O procedimento de atualização nos nós do plano de controle deve ser executado um nó por vez. Selecione primeiro o nó do plano de controle que deseja atualizar. Ele deve conter o arquivo **/etc/kubernetes/admin.conf**  

**upgrade kubeadm**  
Execute os comandos abaixo para atualizar o kubeadm. Lembrando que esses comandos são para sistemas Debian/Ubuntu.  

* **Faça o unhold no pacote**: `apt-mark unhold kubeadm`  
* **Verifique as versões disponíveis**: `apt list -a kubeadm`  
* **Atualize a lista de pacotes**: `apt update`  

⚠️ os passos abaixo ficaram diferente da documentação do Kubernetes, pois eu iniciei a instalação adicionando a chave e o repositório manualmente.  

* **Baixe a chave de assinatura pública para os repositórios de pacotes do Kubernetes**: `curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg`  

* **Adicione o repositório**: `echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list`  
* **Atualize a lista de pacotes**: `apt update`  
* **Verifique as versões disponíveis**: `apt list -a kubeadm`
<div align="center"><img width="563" height="375" alt="image" src="https://github.com/user-attachments/assets/442abab9-2ebe-4a12-8cb2-3ebfdca28e41" /></div>

* **Instale a nova versão**: `apt-get install kubeadm='1.36.5-1.1'`  
* **Verifique a versão do pacote**: `kubeadm version`  
* **Marque o pacote como hold**: `apt-mark hold kubeadm`  

Agora, devemos usar o **upgrade plan**. Este comando verifica se o seu cluster pode ser atualizado e busca as versões para as quais você pode atualizar. Ele também exibe uma tabela com os estados de versão da configuração dos componentes.  

* **Faça a checagem do plano de atualização**: `kubeadm upgrade plan`  

Após executar o **kubeadm upgrade plan**, o Kubernetes fornece todo o plano de atualização, inclusive o comando para atualizar o cluster.  
<div align="center"><img width="567" height="429" alt="image" src="https://github.com/user-attachments/assets/acf4a4d0-681b-4658-8e7f-60962cb61856" /></div>

* **Execute a atualização**: `kubeadm upgrade apply v1.36.5`  

Após esses comandos, o cluster foi atualizado com sucesso.  
<div align="center"><img width="568" height="36" alt="image" src="https://github.com/user-attachments/assets/5b5ce74f-eec9-4172-9e5e-66fa5570b91d" /></div>

* **Ainda no Control plane, execute**: `kubeadm upgrade node`  
<br>

## Atualização dos nodes workers.
Agora, devemos realizar a ação de "drenar" os pods de todos os nodes, incluindo o Control plane, inicie com os comandos abaixo:  

**kubectl drain**  
O comando **`kubectl drain`** é usado para esvaziar (drain) um nó do Kubernetes, removendo de forma controlada os Pods antes de realizar uma manutenção, como uma atualização, reinicialização ou substituição do servidor.  

A flag **--ignore-daemonsets** (usada no comando abaixo) informa ao **kubectl drain** para ignorar os Pods gerenciados por um DaemonSet durante o processo de drenagem do nó.  

Sem essa flag, o comando `kubectl drain` falha ao encontrar Pods de DaemonSet, pois eles não podem ser removidos da mesma forma que Pods comuns.  

* **Faça a drenagem no Control plane**: `kubectl drain controlplane --ignore-daemonsets`  
* **Faça o unhold nos pacotes**: `apt-mark unhold kubelet kubectl`  
* **Instale os pacotes atualizados**: `apt-get install kubelet='1.36.5-1.1' kubectl='1.36.5-1.1'`  
* **Marque os pacotes como hold**: `apt-mark hold kubelet kubectl`  
* **Reinicie o daemon do sistema**: `systemctl daemon-reload`  
* **Reinicie o kubelet**: `systemctl restart kubelet`

Após esses passos, o Control plane foi atualizado para a versão **1.36.5**  
<div align="center"><img width="566" height="57" alt="image" src="https://github.com/user-attachments/assets/0a3eed14-269c-4517-abde-73559ac9a66a" /></div>

* **Libere o node para receber pods**: `kubectl uncordon controlplane`

**kubectl uncordon.**  
O comando **`kubectl uncordon`** é usado para reativar um nó (node) para receber novos Pods após uma manutenção.  

**kubectl cordon**  
O comando **`kubectl cordon`** é usado para marcar um node como cordon, e, com isso, não serão agendados novos Pods neste node.  

Quando é executado o comando **`kubectl cordon <node>`**, uma Taint de **NoSchedule** é adicionada a este Node.  
<div align="center"><img width="561" height="18" alt="image" src="https://github.com/user-attachments/assets/4232e749-bb82-452e-b0fd-7472424b5ac6" /></div>

Durante um upgrade ou manutenção de um nó, o fluxo típico é:

* **`kubectl cordon`**: impede novos Pods no nó;  
* **`kubectl drain`**: remove os Pods existentes de forma controlada;  
* **`kubectl uncordon`**: permite novamente o agendamento de pods no nó.  

Agora, execute **`kubectl uncordon <node>`** para permitir novamente o agendamento de Pods.  
<br>

**Atualização dos nodes workers.**  
Nesse momento, é necessário atualizar os nodes workers. Para mais informações, verifique a documentação **[upgrading Linux nodes](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/upgrading-linux-nodes/)**. Acesse os nodes workers e execute os comandos abaixo:  

* **Faça o unhold no pacote**: `apt-mark unhold kubeadm`

⚠️ como informando na atualização do Control plane, os passos abaixo ficaram diferente da documentação do Kubernetes, pois eu iniciei a instalação adicionando a chave e o repositório manualmente.  

* **Baixe a chave de assinatura pública para os repositórios de pacotes do Kubernetes**: `curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg`  

* **Adicione o repositório**: `echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list`  
* **Atualize a lista de pacotes**: `apt update`  
* **Verifique as versões disponíveis**: `apt list -a kubeadm`  
* **Instale a nova versão**: `apt-get install kubeadm='1.36.5-1.1'`  
* **Execute o upgrade node**: `kubeadm upgrade node`  
* **Verifique a versão do pacote**: `kubeadm version`  

Agora, é necessário executar o comando **`kubectl drain`** para drenar os pods para outro node e atualizar o kubelet e o kubectl. O kubectl drain deve ser realizado no Control plane.  

* **Execute o kubectl drain**: `kubectl drain <node> --ignore-daemonsets --force`  

No comando anterior, como o node tinha Pods ainda, foi necessário usar a flag **--force**  
Agora, volte ao node worker e execute os passos abaixo:

* **Faça o unhold nos pacotes**: `apt-mark unhold kubelet kubectl`  
* **Instale os pacotes atualizados**: `apt-get install kubelet='1.36.5-1.1' kubectl='1.36.5-1.1'`  
* **Marque os pacotes como hold**: `apt-mark hold kubelet kubectl`  
* **Reinicie o daemon do sistema**: `systemctl daemon-reload`  
* **Reinicie o kubelet**: `systemctl restart kubelet`  

Após esses passos, todos os nodes foram atualizados, porém, eles ainda não aceitam receber pods. 
<div align="center"><img width="567" height="66" alt="image" src="https://github.com/user-attachments/assets/bbe95710-d72a-4d7b-a152-ff43936cd84e" /></div>

Agora, no Control plane, execute **`kubectl uncordon <node>`** nos nós workers. Após esses passos, os nodes foram atualizados com sucesso.  

⚠️ Lembrando que esses passos foram realizados em um ambiente de laboratório... em um ambiente real, os nodes workers devem ser atualizados um de cada vez...  
