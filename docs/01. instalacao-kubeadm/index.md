# Instalação do Kubeadm.

## Infraestrutura do cluster Kubernetes.  
Iremos preparar 3 VMs com sistema operacional Debian e/ou Ubuntu e nelas iremos instalar e configurar todos os componentes da estrutura do Cluster Kubernetes.  
<div align="center"><img width="845" height="403" alt="image" src="https://github.com/user-attachments/assets/b00014dd-b680-4dc6-aa39-2ea797d02869" /></div>

**Entendendo os componentes de uma instalação do cluster Kubernetes.**  
Antes de iniciar a instalação de um cluster do Kubernetes, devemos entender todos os seus componentes.  
<br>

**KUBEADM.**  
O **[kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)** é uma ferramenta oficial do Kubernetes criada para automatizar a infraestrutura de criação de um cluster. Pense nele como o "instalador manual por excelência": ele cuida de toda a parte chata e complexa de configurar os componentes principais (como o painel de controle, certificados de segurança e tokens de autenticação) para que o cluster siga as melhores práticas de segurança.  

Enquanto outras ferramentas criam clusters inteiros na nuvem com um clique (como o Terraform ou instâncias gerenciadas tipo EKS/GKE), o kubeadm é focado em configurar o software do Kubernetes em máquinas que você já preparou (sejam VMs locais, servidores físicos ou instâncias na nuvem).  

**O que o kubeadm faz na prática?**  
O fluxo de trabalho principal do kubeadm se resume a dois comandos mágicos:  

**1. kubeadm init**: executado na máquina que será o nó do painel de controle (Control Plane ou Master). Ele inicializa o banco de dados do cluster (etcd), gera os certificados SSL e inicia os componentes essenciais (API Server, Controller Manager, Scheduler).  

**2. kubeadm join**: executado nos nós de trabalho (workers). Esse comando usa um token gerado pelo init para conectar à máquina com segurança ao nó principal, expandindo a capacidade do seu cluster.  
<br>

**KUBELET.**  
Se o **[kubeadm](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/)** é o instalador que monta o cluster, o kubelet é o "gerente local" ou o "capataz" de cada máquina (nó) dentro do Kubernetes.  

O kubelet é um agente que roda em todos os nós do cluster (tanto no Master/Control Plane quanto nos workers). A principal função dele é garantir que os containers que deveriam estar rodando naquela máquina específica estejam, de fato, vivos, saudáveis e operando conforme o esperado.  

**O que o kubelet faz na prática?**  
O funcionamento do kubelet é baseado em um ciclo constante de checagem. Ele não toma grandes decisões sozinho; ele apenas obedece a ordens que vêm de cima (do painel de controle).  

* **Recebe as ordens (PodSpec)**: o ponto central do Kubernetes (o API Server) envia para o kubelet uma lista de diretrizes chamada **PodSpec** (um arquivo YAML/JSON que descreve como o Pod deve ser). O kubelet olha e diz: "Ok, preciso rodar 2 containers da imagem X nessa minha máquina".  

* **Conversa com o Container Runtime**: o kubelet não sabe criar containers sozinho. Ele pega essa ordem e aciona o Container Runtime da máquina (como o containerd ou CRI-O) através de uma interface chamada CRI (Container Runtime Interface) para que ele baixe a imagem e suba os containers.  

* **Monitora a saúde (probes)**: ele fica vigiando os containers locais. Se você configurou um teste de vida (Liveness Probe) e o container travar, o kubelet percebe e reinicia aquele container imediatamente.  
* **Reporta o status de volta**: periodicamente, ele envia relatórios para o API Server dizendo: "olha, a máquina está com X% de memória livre e os containers que você me pediu estão rodando perfeitamente".  

**Uma analogia simples:**  
Pense no Kubernetes como uma grande rede de franquias de fast-food:  

* O Control Plane (Master) é a diretoria da empresa. Ela decide o cardápio e qual loja vai atender qual pedido.  

* O kubelet é o gerente local de uma filial específica. Ele recebe o pedido da diretoria, grita para os cozinheiros (Container Runtime) prepararem o sanduíche (os containers) e garante que a cozinha não esteja pegando fogo. Se um cozinheiro faltar ou um ingrediente estragar, ele avisa a diretoria.  

**O que ele NÃO faz?**  

* Ele não gerencia o cluster global: o kubelet só enxerga a própria máquina onde está instalado. Ele não sabe e não se importa com o que está acontecendo nos outros nós do vizinho.  

* Ele não faz o agendamento (**scheduling**): ele não decide onde um Pod vai rodar. Quem decide isso é o kube-scheduler no nó Master. O kubelet apenas aceita o Pod depois que o scheduler diz: "Esse vai para a sua máquina".  

Existem duas formas de visualizar, de forma básica, informações do kubelet.

* **Verificar a execução do serviço**: `systemctl status kubelet`  
* **Verificar os logs**: `journalctl -u kubelet`  
<br>

**KUBE API-SERVER.**  
O kube-apiserver (Kubernetes API Server) é o componente central de comunicação do Kubernetes. Ele é responsável por receber as requisições feitas ao cluster e permitir que os demais componentes consultem ou alterem o estado do cluster.  

🔑 **principais funções:**  

* **Ponto central de comunicação**: é o único componente que conversa diretamente com o banco de dados etcd para ler e salvar o estado do cluster;  
* **Autenticação e autorização**: verifica quem está fazendo a requisição (tokens, certificados) e se possui permissão (RBAC);  
* **Controle de admissão**: valida se o formato do recurso enviado (ex: um Pod) está correto e aplica regras antes de salvá-lo;  
* **Mecanismo de watch**: permite que outros componentes assinem notificações para reagir imediatamente quando um recurso muda de estado.  
<br>

**KUBE CONTROLLER-MANAGER.**  
O kube-controller-manager é um dos principais componentes do Control Plane do Kubernetes. Ele é responsável por executar diversos controllers, que ficam continuamente verificando se o estado atual do cluster corresponde ao estado desejado.

Basicamente, o controller-manager tenta fazer o que está acontecendo no cluster ficar igual ao que foi declarado pelo administrador.  
<br>

**KUBE SCHEDULER.**  
O **[kube-scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)** é o componente do control plane responsável por selecionar o melhor nó (node) do cluster para rodar os Pods recém-criados ou que ainda não foram atribuídos a nenhum servidor.  

Ele atua logo após o kube-apiserver salvar o Pod no banco de dados, mas ele não inicia o Pod diretamente. Ele apenas toma a decisão e avisa o servidor correspondente.  
<br>

**KUBE PROXY.**  
O kube-proxy é o componente de rede que roda em cada nó (node) do seu cluster Kubernetes. A função principal dele é encaminhar o tráfego de rede para os Pods corretos quando uma requisição é feita a um **[Service](https://kubernetes.io/docs/concepts/services-networking/service/)**.  
 
Enquanto o kube-apiserver gerencia as regras e o kube-scheduler escolhe onde os Pods rodam, o kube-proxy garante que os Pods consigam conversar entre si e com o mundo exterior.  
<br>

**KUBECTL.**  
O Kubernetes fornece uma ferramenta de linha de comando para se comunicar com a camada de gerenciamento de um cluster Kubernetes usando a API do Kubernetes. Esta ferramenta é chamada **[kubectl](https://kubernetes.io/pt-br/docs/reference/kubectl/)**.

Para configuração, o kubectl procura por um arquivo chamado **config** no diretório **$HOME/.kube**. Você pode especificar outros arquivos kubeconfig definindo a variável de ambiente **KUBECONFIG** ou configurando a flag **--kubeconfig**.
<div align="center"><img width="815" height="446" alt="image" src="https://github.com/user-attachments/assets/2bd3438f-1116-48cb-bd18-17e7f2d411ee" /></div>
<br>

**Pontos de atenção na instalação de um cluster Kubernetes.**  
Os pontos abaixo devem ser verificados antes da instalação de um cluster Kubernetes. Verifique todas as orientações em **[Instalando o kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)**.  

**Verifique se o endereço MAC e o product_uuid são únicos para cada nó.**  

* Você pode obter o endereço MAC das interfaces de rede usando o comando **`ip link`** ou **`ifconfig -a`**  
* O **product_uuid** pode ser verificado usando o comando **`sudo cat /sys/class/dmi/id/product_uuid`**  

É muito provável que os dispositivos de hardware tenham endereços únicos, embora algumas máquinas virtuais possam ter valores idênticos. O Kubernetes usa esses valores para identificar exclusivamente os nós do cluster. Se esses valores não forem exclusivos para cada nó, o processo de instalação poderá falhar.  

**Configuração de swap.**  
O comportamento padrão de um kubelet é falhar ao iniciar se memória swap for detectada em um nó. Isso significa que o uso de swap deve ser desativado ou tolerado pelo kubelet.

* Para permitir o uso de swap, adicione **failSwapOn: false** à configuração do kubelet ou como um argumento de linha de comando. **Obs:** mesmo que **failSwapOn: false** seja fornecido, as cargas de trabalho não terão acesso à área de swap por padrão. Isso pode ser alterado definindo um **swapBehavior**, também no arquivo de configuração do kubelet. Para usar a área de swap, defina um **swapBehavior** diferente da configuração padrão **NoSwap**. Consulte **[Gerenciamento de memória swap](https://kubernetes.io/docs/concepts/cluster-administration/swap-memory-management/)** para obter mais detalhes.  

* Para desativar a troca de memória (swap), você pode usar o comando **`sudo swapoff -a`** para desativá-la temporariamente. Para que essa alteração seja permanente após reinicializações, certifique-se de que a troca de memória esteja desativada em arquivos de configuração como **/etc/fstab** ou **systemd.swap**, dependendo de como ela foi configurada no seu sistema.  
<br>

**Portas e protocolos.**  
Ao executar o Kubernetes em um ambiente com limites de rede rígidos, como um data center local com firewalls de rede física ou redes virtuais na nuvem pública, é útil estar ciente das portas e protocolos usados pelos componentes do Kubernetes. Veja mais informações em **[Ports and Protocols](https://kubernetes.io/docs/reference/networking/ports-and-protocols/)**.  

Abaixo, as portas de comunicação que o Control plane utiliza:  
<div align="center"><img width="580" height="122" alt="image" src="https://github.com/user-attachments/assets/31107be8-3d53-4c46-992e-3bf67c91239a" /></div>

**Obs:** toda porta marcada por * é customizável, você precisa se certificar que a porta alterada também esteja aberta.  
**Obs:** embora as portas do etcd estejam incluídas na seção do plano de controle, você também pode hospedar seu próprio cluster etcd externamente ou em portas personalizadas.  

Abaixo, as portas de comunicação que os workers utilizam:  
<div align="center"><img width="580" height="103" alt="image" src="https://github.com/user-attachments/assets/bc20beda-b9d4-43c6-8b16-c792b33cf6e4" /></div>

**Instalação do container runtime.**  
Para executar containers em Pods, o Kubernetes utiliza um **container runtime** (tempo de execução de container).  

Por padrão, o Kubernetes utiliza a Container Runtime Interface (CRI) para interagir com o **container runtime** escolhido.  

Se você não especificar um **runtime**, o kubeadm tenta detectar automaticamente um **container runtime** instalado, verificando uma lista de **endpoints** conhecidos.  

Caso múltiplos **container runtimes** sejam detectados ou nenhum deles seja encontrado, o kubeadm emitirá um erro e solicitará que você especifique qual deseja utilizar.  

Veja **[container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)** para mais informações.  
<br>

## Início da instalação do cluster Kubernetes.
Uma boa prática antes de iniciar a instalação do cluster propriamente, é certificar-se de que os hosts se comunicam corretamente, com isso, coloque os hostnames e IPs no arquivo /etc/hosts de todos os servidores.  
<div align="center"><img width="358" height="75" alt="image" src="https://github.com/user-attachments/assets/1d7bc029-e4ed-43bf-9147-00398857f34e" /></div>

* **Atualize a lista de repositórios**: `apt update`  

**Desativando o espaço de swap.**  
Para desativar a memória swap em cada servidor do seu cluster Kubernetes, siga estes passos:  

* **Desabilitar todos os espaços de swap**: `sudo swapoff -a`  
* **Comentar os espaços de swap no fstab**: `sed -e '/swap/s/^/#/g' -i /etc/fstab`

**Configurar o sysctl.**  
Para definir as configurações **sysctl** específicas das quais o Kubernetes depende, você pode atualizar os parâmetros do kernel do sistema. Essas configurações garantem desempenho e compatibilidade ideais para o Kubernetes. Veja como configurar as opções necessárias:  

```
cat >> /etc/sysctl.conf << EOF
net.ipv4.ip_forward = 1
net.ipv6.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
```

* **Habilite também os parâmetros em tempo real com o comando**: `sudo sysctl -w net.ipv4.ip_forward=1`

Esse comando ajusta o seguinte parâmetro do kernel:  
<div align="center"><img width="568" height="47" alt="image" src="https://github.com/user-attachments/assets/bfbb81fa-257a-4f4b-8689-d289607842d3" /></div>

Ao definir esses parâmetros **sysctl**, você garante que seu sistema esteja configurado corretamente para atender aos requisitos de rede do Kubernetes e ao encaminhamento do tráfego de rede dentro do cluster. Essas configurações são essenciais para o bom funcionamento dos componentes de rede do Kubernetes.  

* **Execute o seguinte comando para aplicar as alterações**: `sysctl --system`  

### Instalação do containerd.
Nesta etapa, instalaremos o containerd em cada nó. O containerd serve como um ambiente de execução de contêineres crucial, responsável por gerenciar e executar contêineres, que são as unidades fundamentais das aplicações Kubernetes. O containerd fornece a infraestrutura necessária para a orquestração de contêineres, garantindo a implantação e o gerenciamento eficientes de cargas de trabalho containerizados dentro do ecossistema Kubernetes.  

Para a prova CKA, o container runtime padrão e mais amplamente recomendado é o containerd. Outras opções totalmente suportadas incluem o CRI-O e o cri-dockerd (necessário caso precise utilizar o Docker).  

Geralmente, você não precisa instalar um container runtime do zero no dia do exame, pois ele já vem pré-instalado. Porém, você deve saber como configurá-lo, reiniciá-lo ou diagnosticar problemas. Caso precise instalar um por conta própria, siga as instruções na **[documentação oficial do Kubernetes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)**.  

**Siga os comandos abaixo para instalar o containerd em um sistema Debian 12.**  

* `apt update`  
* `apt install ca-certificates curl`  
* `sudo install -m 0755 -d /etc/apt/keyrings`  
* `sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc`  

**Adicione o repositório do Docker**:  
```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

* **Atualize a lista de repositórios**: `apt update`  
* **Instale o containerd em todos os hosts**: `apt install containerd`

**Configurar o containerd.**  
Após instalar o containerd, o próximo passo é configurá-lo para garantir o desempenho ideal e a compatibilidade com seu ambiente. O arquivo de configuração do containerd está localizado em /etc/containerd/config.toml. Embora a configuração padrão forneça um bom ponto de partida para a maioria dos ambientes, faremos um pequeno ajuste para habilitar o suporte a Cgroups do Systemd, o que é essencial para o gerenciamento adequado de contêineres. Vamos prosseguir com a configuração do containerd:

* **Crie o diretório de configuração (se não existir):** `mkdir -p /etc/containerd`  
* **Gere a configuração padrão do sistema**: `containerd config default | sudo tee /etc/containerd/config.toml > /dev/null`  
* **Modifique o arquivo para ativar o SystemdCgroup**: `sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml`  

Essa alteração de configuração habilita o suporte **SystemdCgroup** no containerd, garantindo a compatibilidade com contêineres gerenciados pelo systemd. Após realizar esses ajustes, o containerd será configurado com suporte ao **SystemdCgroup**, proporcionando maior compatibilidade para o gerenciamento de contêineres em um ambiente systemd.  

* **Recarregue o serviço do containerd**: `systemctl daemon-reload`  
* **Habilite o serviço do containerd**: `systemctl enable --now containerd.service`  
* **Reinicie o sistema operacional**: `systemctl reboot`  
* **Após o sistema reiniciar, verifique o status do serviço**: `systemctl status containerd`  
<div align="center"><img width="559" height="161" alt="image" src="https://github.com/user-attachments/assets/51a161da-fd02-4a7a-b4e8-9652d33c6db5" /></div>

### Instalação dos pacotes do Kubernetes.
Essa etapa será realizada apenas no Control Plane. Neste momento, estou instalando a versão **1.35**, pois, mais a frente, será visto como atualizar a versão do Kubernetes.  

* **Atualize a lista de repositórios**: `apt update`  
* **Instale os pacotes a seguir**: `apt-get install apt-transport-https ca-certificates curl gpg`  
* **Baixe a chave de assinatura pública para os repositórios de pacotes do Kubernetes**: `curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg`  

Adicione o repositório Kubernetes apropriado apt. Observe que este repositório contém pacotes apenas para o Kubernetes 1.35; para outras versões secundárias do Kubernetes, você precisa alterar a versão secundária do Kubernetes na URL para corresponder à versão desejada (você também deve verificar se está lendo a documentação da versão do Kubernetes que pretende instalar):  

* **Adicione o repositório**: `echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list`  
* **Como foi adicionado novos repositórios, atualize a lista**: `apt update`  
* **Instale os pacotes do Kubernetes**: `apt install kubelet kubeadm kubectl`  
* **Marque os pacotes como hold**: `apt-mark hold kubelet kubeadm kubectl`  

Após isso, verifique as versões dos pacotes:  

* **`kubectl version`**  
* **`kubeadm version`**  
* **`kubelet --version`**  

**Usando o kubeadm para criar o cluster.**  
Execute o comando **`kubeadm init --kubernetes-version=1.35.6 --pod-network-cidr=192.168.0.0/16`** para iniciar o cluster Kubernetes na versão **1.35.6**  

Este comando é executado apenas no Control plane. Abaixo, para entender os parâmetros utilizados.  

* **--kubernetes-version=1.35.6**: especifica a versão que o Kubernetes deve instalar, nesse caso, **1.35.6**. Sem esse parâmetro, o kubeadm tenta utilizar a versão estável mais recente disponível. Ao executá-lo, você garante que o cluster será inicializado exatamente com a versão desejada;

* **--pod-network-cidr=192.168.0.0/16**: define a faixa de endereços IP reservada para os Pods.  

Após o comando **kubeadm init** ser finalizado, irá aparecer a tela abaixo informando que o cluster Kubernetes foi inicializado e apresentando os comandos para prosseguir com a configuração do cluster:  
<div align="center"><img width="790" height="304" alt="image" src="https://github.com/user-attachments/assets/f446a897-4b90-4fe6-acb2-fb813fa114ad" /></div>

**Configurar o arquivo kubeconfig.**  
Configure o arquivo kubeconfig para habilitar a comunicação com o cluster Kubernetes. Execute os seguintes comandos:  

```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## Comandos de gerenciamento.
Após finalizar a instalação do cluster, execute o comando **`kubeadm config images list`**  
Este comando é usado para listar todas as imagens de container que o kubeadm precisa para instalar ou atualizar um cluster Kubernetes.  

Agora, começaremos a trabalhar com os comandos de gerenciamento do Kubernetes. 

Sempre que o administrador quiser ver informações de componentes do cluster Kubernetes, devemos usar os comandos **`kubectl get`**.  
<br>

**kubectl get nodes**  
O comando **`kubectl get nodes`** é usado para listar todos os nós (nodes) registrados em um cluster Kubernetes. É um dos primeiros comandos utilizados para verificar se o cluster está funcionando corretamente. Abaixo, a saída do primeiro **`kubectl get nodes`**  
<div align="center"><img width="457" height="34" alt="image" src="https://github.com/user-attachments/assets/e92590d9-a15b-4577-9538-eaade1aaeb6e" /></div>

Na saída do comando anterior, são apresentado as seguintes informações:  

* **NAME**: nome do nó;  
* **STATUS**: estado do nó (Ready, NotReady, etc);  
* **ROLES**: função do nó (Control plane, worker ou none);  
* **AGE**: há quanto tempo o nó faz parte do cluster;  
* **VERSION**: versão do Kubernetes em execução no nó.  

Abaixo, as principais opções do comando **`kubectl get nodes`**:  

* Utilizando **`-o wide`** (significa output wide), ou seja, saída estendida. Ele faz com que o comando mostre mais colunas de informação, além do resumo padrão.  
* Inclua **`-w`** para ficar acompanhando a implantação de novos recursos.  
* Para ver as labels dos nodes, utilize **`--show-labels`**

**Obs:** os parâmetros **`-A`** e **`-o wide`** podem ser utilizados em qualquer comando da família **`get`**.  
<br>

**kubectl apply**  
O comando **`kubectl apply`** é utilizado para criar ou atualizar recursos em um cluster Kubernetes a partir de arquivos YAML ou JSON. Ele compara a configuração desejada com o estado atual do cluster e aplica apenas as alterações necessárias. Veja abaixo algumas opções do **`kubectl apply`**:  

* **`kubectl apply -f (--filename)`**: com esse comando, é possível especificar o arquivo, diretório ou URL contendo os manifestos que serão aplicados no cluster.  
<br>

**kubectl create**  
O comando **`kubectl create`** é usado para criar novos recursos em um cluster Kubernetes. Diferentemente do **kubectl apply**, ele não atualiza um recurso que já existe: se encontrar um recurso com o mesmo nome, retorna um erro. Veja abaixo opções do **`kubectl create`**:  

* **`kubectl create -f (--filename)`**: cria um recurso utilizando um arquivo YAML ou JSON.  
<br>

**Usando o dry-run**  
No Kubernetes, **`dry-run`** é um modo de simulação: ele mostra o que seria feito, sem aplicar nenhuma alteração real no cluster. É muito usado para validar manifests, gerar YAML e evitar erros antes de criar/alterar recursos. Veja abaixo mais opções:  

**Execução do kubectl run com dry-run**: `kubectl run girus --image alpine --dry-run=client`  

* Incluindo **`-o yaml`**, os parâmetros do recurso que seria criado são apresentados na tela no formato YAML;  
* Direcione a saída desse comando para um arquivo com **`>`** para criar um arquivo YAML contendo essa configuração.  

**Abaixo, o comando para criação de um arquivo YAML com a configuração de pod**  

* `kubectl run girus --image alpine --dry-run=client -o yaml > pod.yaml`  

**Qual a diferença entre dry-run=client e dry-run=server?**  

* Com **`--dry-run=client`**, o Kubernetes executa a simulação localmente, no cliente **kubectl**, sem enviar a requisição para a API do Kubernetes.  
* Com **`--dry-run=server`**, o Kubernetes envia a requisição para a API, que processa e valida o recurso, mas não o persiste no cluster.  
<br>

**kubeadm reset**  
O comando **`kubeadm reset`** é usado para desfazer a configuração de um nó Kubernetes criada pelo kubeadm, retornando o nó a um estado próximo ao anterior à inicialização (`kubeadm init`) ou à entrada no cluster (`kubeadm join`).  

Quando executado, o **`kubeadm reset`** normalmente:  

* Remove os manifestos dos componentes do Control plane em **/etc/kubernetes/manifests**;  
* Remove certificados, chaves e arquivos de configuração em **/etc/kubernetes**;  
* Remove a configuração do **kubelet** relacionada ao cluster;  
* Remove o estado local do **etcd** se este nó for um nó de controle com etcd local;  
* Tenta limpar algumas regras de rede criadas durante a configuração do cluster.  

**Quando usar?**  
O **`kubeadm reset`** é útil quando:  

* A execução de **`kubeadm init`** falhou e você deseja tentar novamente;  
* Você quer remover um nó de um cluster para ingressá-lo novamente;  
* Está recriando um laboratório ou ambiente de testes;  
* Precisa limpar a configuração do Kubernetes antes de reinstalar.  

Atenção, se o nó ainda faz parte de um cluster em produção, o procedimento recomendado é primeiro removê-lo do cluster.  
<br>

**kubectl describe**  
O **`kubectl describe`** é um comando do Kubernetes usado para exibir informações detalhadas e em tempo real sobre um recurso do cluster.  

Ele é essencial para debug, análise de problemas e entendimento do estado real dos recursos. Ele pode ser usado para descrever vários recursos do Kubernetes, como pods, nodes, deployments...  

O comando **`kubectl describe node`** é útil para visualizar informações detalhadas do node... algumas das principais informações são:  

* **Addresses**: mostra os endereços associados ao node;  
* **Capacity**: mostra a capacidade total de recursos do node;  
* **Allocatable**: mostra quanto dos recursos o Kubernetes considera disponível para alocação aos Pods, depois de reservar recursos para o próprio sistema e componentes do Kubernetes;  
* **System Info**: apresenta informações sobre o ambiente onde o node está executando;

* **Conditions**: indica a condição de saúde. As principais condições podem ser:  
    * **Ready**: se o node está pronto para executar Pods;  
    * **MemoryPressure**: indica pressão/falta de memória;  
    * **DiskPressure**: indica falta de espaço ou problemas relacionados disco;  
    * **PIDPressure**: indica falta de PIDs disponíveis;  
    * **NetworkUnavailable**: indica problema relacionado à rede do Node.
 <br>

**Autocomplete para o Kubernetes.**  
É possível, executando o **kubectl**, configurar o autocomplete para comandos... para isso, siga os passos abaixo:  

* **Carregue o kubectl completion**: `source <(kubectl completion bash)`  
* **Configure no seu usuário**: `echo "source <(kubectl completion bash)" >> ~/.bashrc`  
<br>

**aliases**  
Para a prova CKA (Certified Kubernetes Administrator), utilizar aliases pode economizar bastante tempo. Como a prova é prática e tem tempo limitado, é comum configurar alguns aliases logo no início do exame. 

Segue abaixo alguns aliases que podem ser inclusos no $HOME/.bash_profile:

* alias k="kubectl"  
* alias kg="kubectl get"  
* alias kgp="kubectl get pods"  
* alias kgpw="kubectl get pods -o wide"  
<div align="center"><img width="342" height="133" alt="image" src="https://github.com/user-attachments/assets/16c1a16d-43b5-4948-a03b-70de2f541a67" /></div>
