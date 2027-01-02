# Networking.
## CNI.
CNI é uma especificação e conjunto de bibliotecas para a configuração de interfaces de rede em containers. A CNI permite que diferentes soluções de rede sejam integradas ao Kubernetes, facilitando a comunicação entre os Pods (grupos de containers) e serviços. Com isso, temos diferentes plugins de redes, que seguem a especificação CNI, e que podem ser utilizados no Kubernetes. O Weave Net é um desses plugins de rede. Outro plugin de rede é o Calico.  

Alguns pontos importantes referentes a CNI são:  

* A Container Network Interface (CNI) é a interface comum utilizada para a configuração de rede ao iniciar o processo kubelet em um nó worker;  
* É uma interface comum de rede de containers, não estando limitada apenas ao Kubernetes;  
* A CNI não trata da rede em si; isso é feito pelo plugin de rede;  
* A configuração pode estar em /etc/cni/net.d/  
<br>

## Calico.
O **Calico** é uma plataforma única para redes, segurança de rede e observabilidade para qualquer distribuição Kubernetes na nuvem, em infraestruturas locais ou na borda.  

Seja você um iniciante no Kubernetes ou esteja operando em grande escala, as edições de código aberto, corporativa e em nuvem do Calico fornecem a rede, a segurança e a observabilidade de que você precisa. As principais vantagens do Calico são:  

* Uma plataforma única para atender a todas as necessidades de rede, segurança de rede e observabilidade para ambientes Kubernetes;  
* Controles consistentes de rede e segurança de rede para qualquer distribuição Kubernetes, garantindo a portabilidade da carga de trabalho;  
* Capacidade de dimensionar redes e segurança de rede para aplicações multi-cluster, máquinas virtuais e servidores físicos sem software adicional.  

Abaixo, irei descrever componentes e informações do Calico.  

**IPPool.**
No Calico, o **IPPool** (IP Pool) é o recurso que define de onde serão retirados os endereços IP usados pelos Pods.  

* **Para ver os IPPools existentes, execute**: `kubectl get ippool -A`  
* **Para ver mais detalhes do IPPool**: `kubectl describe ippool`  

Abaixo, a saída do comando **`kubectl get ippool`**  
<div align="center"><img width="846" height="44" alt="image" src="https://github.com/user-attachments/assets/12c700b4-e336-44f6-83b0-37dadffbd586" /></div>

Para entender cada campo:  

* **NAME**: nome deste IPPool;  
* **CIDR**: faixa de IPs que o Calico utiliza para os Pods;  
* **VXLAN**: Como o Calico encapsula o tráfego entre nós;  
* **IPIP**: IP-in-IP está desabilitado;  
* **NAT**: o Calico faz NAT para tráfego dos Pods destinado a redes externas;  
* **ALLOCATABLE**: o pool está disponível para alocação de novos IPs;  
* **AGE**: o Pool foi criado a aproximadamente 90 dias.  
<br>

### VXLAN.
No Calico, o VXLAN define como o tráfego de rede dos Pods é transportado entre os Nodes.  

VXLAN significa **Virtual Extensible LAN**. Ele encapsula um pacote de rede dentro de outro pacote UDP para permitir que redes de Pods atravessem a rede física dos Nodes.  

No exemplo acima, a configuração de VXLAN esta CrossSubnet (por padrão)... para entender as principais opções:  

**1. VXLAN: Always**  
Todo tráfego entre Nodes é encapsulado em VXLAN, independentemente de os Nodes estarem na mesma sub-rede ou em sub-redes diferentes.  

* **Vantagem**: funciona bem em ambientes onde você quer que a comunicação entre nodes seja feita de maneira uniforme através de VXLAN.  
* **Desvantagem**: mesmo quando os nodes poderiam se comunicar diretamente, você adiciona o overhead do encapsulamento VXLAN.  
<br>

**2. VXLAN: CrossSubnet**  
O Calico verifica se os nodes estão na mesma subnet.  

**Por que isso pode ser interessante?**  
Porque você evita encapsulamento quando ele não é necessário, mas mantém VXLAN quando os nodes estão em redes diferentes.  

É uma configuração bastante comum em ambientes onde os nodes estão distribuídos em diferentes sub-redes, VLANs ou segmentos de rede.   
<br>

**3. VXLAN: Never**  
Aqui o Calico não utiliza VXLAN. O tráfego não é encapsulado usando VXLAN.  

Nesse cenário, o Calico pode utilizar outros mecanismos de encaminhamento, dependendo da configuração; por exemplo, pode utilizar BGP + roteamento nativo.  
<br>

## CoreDNS.
O CoreDNS é um servidor de DNS modular e extensível, muito usado em ambientes de Kubernetes... em termos simples: ele transforma nomes em endereços IP. Veja abaixo algumas informações adicionais:  

* O Kubernetes executa pods do CoreDNS no namespace kube-system como servidores DNS internos;  
* Esses Pods são expostos pelo serviço kubedns, que, por padrão, oferece acesso no endereço IP 10.96.0.10;  
* Os pods são configurados automaticamente com o endereço IP do serviço kubedns como seu resolvedor de DNS... como resultado, todos os pods podem acessar todos os Serviços pelo nome;  
* Se um Service estiver em execução no mesmo namespace, ele pode ser acessado a partir de um Pod utilizando seu nome de host curto;  
* Se um Service estiver em execução em outro namespace, deve-se utilizar um FQDN no formato **servicename.namespace.svc.clustername**  
* O nome do cluster é definido na configuração do Corefile dentro do ConfigMap do CoreDNS e definido como **cluster.local** caso não tenha sido alterado; utilize **`kubectl get cm -n kube-system coredns -o yaml`** para verificar.
<br>

## Conectando em Pods pelo hostname.
Na demonstração abaixo, irei realizar um teste de conexão simples a um outro Pod:  

* **Crie um Pod para webserver**: `kubectl run webserver --image=nginx`  
* **Faça o Service desse Pod**: `kubectl expose pod webserver --port=80`  
* **Crie um Pod para cliente**: `kubectl run testpod --image=busybox -- sleep 3600`  
* **Faça o teste de conexão**: `kubectl exec -it testpod -- wget webserver`  
<div align="center"><img width="723" height="98" alt="image" src="https://github.com/user-attachments/assets/3d4ae995-add0-487d-935b-7be1062a1601" /></div>
<br>

**Realizando a conexão em um Pod em outro namespace.**  
Agora, para realizar a conexão em um Pod em um namespace diferente, siga os passos abaixo:  

* **Crie o namespace**: `kubectl create ns remote`  
* **Crie o Pod de servidor web**: `kubectl run internginx --image=nginx`  
* **Crie o Service desse Pod**: `kubectl expose pod internginx --port=80`  
* **Crie o Pod para ser o cliente**: `kubectl run remotebox --image=busybox -n remote -- sleep 3600`  

**Obs:** perceba que o Pod **remotebox** está em um namespace diferente...  

* **Verifique as informações de DNS do Pod**: `kubectl exec -it remotebox -n remote -- cat /etc/resolv.conf`  
<div align="center"><img width="591" height="58" alt="image" src="https://github.com/user-attachments/assets/1e985b20-5413-48ed-8ea0-fcd068dd094c" /></div>

Com essa informação, foi possível entender que o meu domínio de pesquisa é o **remote.svc.cluster.local**  

* **Faça uma leitura do registro do DNS do Pod internginx (a leitura irá falhar):** `kubectl exec -it remotebox -n remote -- nslookup internginx`  
* **Faça uma leitura do registro do DNS do Pod internginx com o registro de DNS completo**: `kubectl exec -it remotebox -n remote -- nslookup internginx.default.svc.cluster.local`  
<div align="center"><img width="413" height="121" alt="image" src="https://github.com/user-attachments/assets/02c5bbf7-6db2-4db0-8df7-eae7de208005" /></div>

## Network Policies.
No Kubernetes, uma Network Policy é um conjunto de regras que definem como os Pods podem se comunicar entre si e com outros endpoints de rede. Por padrão, os Pods em um cluster Kubernetes podem se comunicar livremente entre si, o que pode não ser ideal para todos os cenários. As Network Policies permitem que você restrinja esse acesso, garantindo que apenas o tráfego permitido possa fluir entre os Pods ou para/endereços IP externos.  
<br>

**Para que servem as Network Policies?**  
Networks Policies são usadas para:  

* Isolar Pods de tráfego não autorizado;  
* Controlar o acesso à serviços específicos;  
* Implementar padrões de segurança e conformidade.  
<br>

**Conceitos fundamentais: Ingress e Egress.**  

* **Ingress**: regras de ingresso controlam o tráfego de entrada para um Pod;  
* **Egress**: regras de saída controlam o tráfego de saída de um Pod.  

Ter o entendimento desses conceitos é fundamental para entender como as Network Policies funcionam, pois você precisará especificar se uma regra se aplica ao tráfego de entrada ou de saída.  
<br>

**Como funcionam as Network Policies?**  
Network Policies utilizam SELECTORS para identificar grupos de Pods e definir regras de tráfego para eles. A política pode especificar:  

* **Ingress (entrada):** quais Pods ou endereços IP podem se conectar a Pods selecionados;  
* **Egress (saída):** para quais Pods ou endereços IP os Pods selecionados podem se conectar.  
<br>

### Usando Network Policies para gerenciar o tráfego entre Pods.
Se você deseja controlar o fluxo de tráfego no nível de endereço IP ou de porta para os protocolos TCP, UDP e SCTP, pode considerar o uso de NetworkPolicies (políticas de rede) do Kubernetes para aplicações específicas em seu cluster.  

As NetworkPolicies são um recurso centrado na aplicação que permite especificar como um pod pode se comunicar com várias "entidades" de rede (usamos o termo "entidade" aqui para evitar sobrecarregar termos mais comuns, como endpoints e services, que possuem conotações específicas no Kubernetes). As NetworkPolicies aplicam-se a conexões que envolvem um pod em uma ou ambas as extremidades e não afetam outras conexões.  
<br>

**Pré-requisitos.**  
As políticas de rede são implementadas pelo plugin de rede. Para utilizá-las, é necessário empregar uma solução de rede que ofereça suporte a NetworkPolicy. A criação de um recurso NetworkPolicy sem um controlador que o implemente não terá efeito algum.  
<br>

**Usando identificadores.**  
Em NetworkPolicies, três identificadores podem ser usados:  

* **Pods (podSelector):** observe que um Pod não pode bloquear o acesso a si mesmo;  
* **Namespaces (namespaceSelector):** para conceder acesso a namespaces específicos;  
* **IP blocks (ipBlocks):** observe que o tráfego de e para o nó onde um Pod está em execução é sempre permitido.  

Ao definir uma Network Policy baseada em Pod ou namespace, utiliza-se um seletor de rótulo para especificar qual tráfego é permitido de e para os Pods que correspondem a esse seletor.  
<br>

**Criando o primeiro exemplo de NetworkPolicy.**  
Crie o arquivo **nw.yaml** com o conteúdo abaixo. Observe que neste arquivo contém a NetworkPolicy e contém dois Pods que serão alvos das políticas.  
<div align="center"><img width="304" height="252" alt="image" src="https://github.com/user-attachments/assets/a6b1ef35-4f75-41b1-81bd-cec4bb4cf9ae" /></div>

Este trecho acima é o NetworkPolicy, veja os detalhes abaixo:  

* **apiVersion**: usa a API de NetworkPolicy da versão v1;  
* **kind**: informa que o objeto é uma Network Policy;  
* **metadata.name**: nome da política;  
* **spec.podSelector.matchLabels**: a NetworkPolicy será aplicada aos Pods identificados com a label **app: nginx**;    
* **spec.ingress.from.podSelector.matchLabels.access**: esse campo indica qual label um Pod de origem precisa possuir para ter permissão de acessar os Pods protegidos pela NetworkPolicy. Para entender cada campo:  

    * **ingress**: controla quem pode entrar nos Pods selecionados pela política;  
    * **from**: define de onde o tráfego pode vir;  
    * **podSelector**: seleciona os Pods que podem gerar esse tráfego;  
    * **matchLabels**: define quais labels esses Pods precisam possuir;  
    * **access: "true"**: o Pod precisa ter a label **access=true**  

⚠️perceba que na Network Policy tem duas **podSelector** diferentes:  

* **app=nginx**: indica quais Pods serão protegidos por esta NetworkPolicy;  
* **access=true**: indica quais Pods podem acessar os Pods protegidos.

O trecho abaixo são os Pods:
<div align="center"><img width="208" height="491" alt="image" src="https://github.com/user-attachments/assets/eddf6e48-05bf-4c48-8904-15cc87818934" /></div>

Perceba que a política tem a label **app: nginx**, o container **nginx** também tem, mas o Pod **busybox** não tem... pois a política só irá contemplar os Pods que tem **app: nginx**  

* **Aplique a configuração do Network Policy e os Pods**: `kubectl apply -f nw.yaml`  
* **Crie o Service para o Pod NGINX**: `kubectl expose pod nginx --port=80`  
* **Realize o teste de comunicação (irá falhar):** `kubectl exec -it busybox -- wget --spider --timeout=1 nginx`  
<div align="center"><img width="351" height="58" alt="image" src="https://github.com/user-attachments/assets/ee2e3541-8226-4348-90f2-d8e4308fb2ca" /></div>

* **Adicione a label access no Pod**: `kubectl label pod busybox access=true`  
* **Realize o teste novamente**: `kubectl exec -it busybox -- wget --spider --timeout=1 nginx`  
<div align="center"><img width="364" height="39" alt="image" src="https://github.com/user-attachments/assets/d794925f-115e-48dd-9e6a-295eab294e00" /></div>

### Configurando Network Policies para gerenciar o tráfego entre namespaces.
Quando falamos em Network Policies para gerenciar tráfego entre namespaces, estamos falando de usar NetworkPolicy para controlar quais Pods de um Namespace podem se comunicar com Pods de outro Namespace.  

Utilizando o campo **namespaceSelector** é possível selecionar namespaces específicos e aplicar regras de política de rede a todos os pods dentro desses namespaces. Siga os passos abaixo para iniciar um laboratório:  

* **Crie o namespace**: `kubectl create ns nwp-namespace`  

Crie os Pods para esse laboratório com os comandos abaixo:  

* `kubectl run nwp-nginx --namespace=default --labels=app=nwp-nginx --image=nginx:1.17`  
* `kubectl run nwp-busybox --namespace=nwp-namespace --labels=app=sleepy --image=busybox -- sleep 3600`  

* **Crie o Service do Pod nwp-nginx**: `kubectl expose pod nwp-nginx --port=80`  
* **Realize o primeiro teste de comunicação (irá falhar):** `kubectl exec -it nwp-busybox -n nwp-namespace -- wget --spider --timeout=1 nwp-nginx`  
<div align="center"><img width="329" height="38" alt="image" src="https://github.com/user-attachments/assets/828bb298-fc8f-4f15-9ac5-7c63f89df67c" /></div>

* **Para ter sucesso, realize o teste de comunicação com o nome FQDN completo do Pod**: `kubectl exec -it nwp-busybox -n nwp-namespace -- wget --spider --timeout=1 nwp-nginx.default.svc.cluster.local`  
<div align="center"><img width="623" height="40" alt="image" src="https://github.com/user-attachments/assets/eb01fdac-9319-45a8-b5ba-79b311002471" /></div>
<br>

**Criando a política de rede.**  
Para iniciar a política de rede, crie o arquivo **nwp-lab.yaml** com o conteúdo abaixo:  
<div align="center"><img width="320" height="212" alt="image" src="https://github.com/user-attachments/assets/1e79227e-1341-4c75-9907-a53a2129b731" /></div>

* **Aplique a configuração**: `kubectl apply -f nwp-lab.yaml`  
* **Realize o teste novamente (irá falhar):** `kubectl exec -it nwp-busybox -n nwp-namespace -- wget --spider --timeout=1 nwp-nginx.default.svc.cluster.local`  
* **Crie um Deployment para testar a comunicação**: `kubectl create deploy busybox --image=busybox -- sleep 3600`  
* **Execute um teste de um Pod do mesmo namespace (irá funcionar)**: `kubectl exec -it busybox-7675784c4f-gmmzz -- wget --spider --timeout=1 nwp-nginx`  

Os últimos dois comandos irão funcionar porque os Pods estão no mesmo namespace.  



