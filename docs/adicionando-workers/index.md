# Adicionando workers no cluster Kubernetes.
## Instalação do add-on Pod Network.
Para habilitar a comunicação em rede entre os pods em todo o cluster, é necessário implantar uma **[Network Policy Provider](https://kubernetes.io/docs/tasks/administer-cluster/network-policy-provider/)**.  

Um Network Policy Provider é o componente responsável por implementar e aplicar as regras definidas em objetos NetworkPolicy no Kubernetes.  

É importante entender que o Kubernetes define a API de NetworkPolicy, mas não implementa a filtragem de tráfego por si só. Quem faz isso é o plugin de rede (CNI) ou outro componente compatível.  

Existem alguns plugins para o Network Policy, como Weave Net, Cilium, e neste caso, usei o Calico.  
<br>

**Instalando o Calico.**  
O Calico é uma solução de rede (CNI - Container Network Interface) e segurança de rede para Kubernetes. Ele é responsável por permitir que os pods se comuniquem entre si e por controlar esse tráfego através de políticas de rede.  

Em um cluster Kubernetes, o Kubernetes não implementa a rede por conta própria. Em vez disso, ele depende de um plugin CNI, e o Calico é um dos mais utilizados em ambientes de produção.  
<br>

**Tigera Operator.**  
Apenas como informação, o Tigera Operator é um operador do Kubernetes projetado para instalar, atualizar e gerenciar o ciclo de vida do Calico (open-source) ou do Calico Enterprise em clusters Kubernetes e OpenShift.  

* **Implante o Tigera Operator para Calico**: `kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.1/manifests/tigera-operator.yaml`  
* **Baixe o manifesto de recursos personalizados do Calico**: `curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.32.1/manifests/custom-resources.yaml`  

Acesse o arquivo **custom-resources.yaml** e altere a configuração de **cidr 10.244.0.0** para **cidr 192.168.0.0**  
<div align="center"><img width="209" height="19" alt="image" src="https://github.com/user-attachments/assets/5bf9498e-3af3-4673-a6a6-01801142f5d0" /></div>

* **Crie os recursos personalizados do Calico**: `kubectl create -f custom-resources.yaml`  

Aguarde os Pods ficarem **Running**, após isso, o Calico foi implantado corretamente.  
<div align="center"><img width="788" height="296" alt="image" src="https://github.com/user-attachments/assets/625dbd11-8dbc-4736-bcbe-ddf3fcd7184d" /></div>
<br>

## Unindo os workers ao cluster.
Neste momento, devemos unir os nodes workers ao cluster, dessa forma, os passos abaixo devem ser realizados nos dois nodes que serão workers.

* **Atualize a lista de repositórios**: `apt update`  
* **Instale os pacotes a seguir**: `apt-get install apt-transport-https ca-certificates curl gpg`  
* **Baixe a chave de assinatura pública para os repositórios de pacotes do Kubernetes**: `curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg`  

Adicione o repositório Kubernetes apropriado apt. Observe que este repositório contém pacotes apenas para o Kubernetes 1.35; para outras versões secundárias do Kubernetes, você precisa alterar a versão secundária do Kubernetes na URL para corresponder à versão desejada (você também deve verificar se está lendo a documentação da versão do Kubernetes que pretende instalar):  

* **Adicione o repositório**: `echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list`  
* **Como foi adicionado novos repositórios, atualize a lista**: `apt update`  
* **Instale os pacotes do Kubernetes**: `apt install kubelet kubeadm kubectl`  
* **Marque o pacote para não atualizar**: `apt-mark hold kubelet kubeadm kubectl`  

Os pacotes acima foram instalados apenas pela possibilidade de futuramente os nodes workers serem transformados em Control plane. Por padrão, para funcionar como worker, seria necessário apenas o kubelet.

Agora, devemos unir os nodes workers ao cluster do Kubernetes. O comando para unir os nodes ao cluster é o **`kubeadm join`**. Esse comando é gerado no momento da inicialização do cluster, mas se você perdeu o comando, é possível gerar novamente com o comando **`kubeadm token create --print-join-command`**  

Copie esse comando gerado e execute nos nodes workers. Após isso, os nodes foram adicionados ao cluster e se encontram **Ready**.  
<div align="center"><img width="501" height="75" alt="image" src="https://github.com/user-attachments/assets/6170a343-f362-4c35-8080-7477e391bbc2" /></div>

**Obs**: use o comando **`kubectl get nodes -o wide`** para ver a saída com mais detalhes.  
<br>

**Arquivo ~/.kube/config**  
O arquivo **~/.kube/config** é o arquivo de configuração do cliente **kubectl**. Ele informa ao kubectl como se conectar a um ou mais clusters Kubernetes.  

Esse arquivo é criado manualmente ou por ferramentas como kubeadm, provedores de nuvem (OCI, AWS, GCP, Azure) ou utilitários específicos do cluster.  

Você copiando esse arquivo para outros usuários no Linux, esses usuários conseguirão se conectar ao cluster Kubernetes. Abaixo, um resumo de cada campo desse arquivo:  

* **apiVersion**: versão da API do arquivo de configuração;  
* **kind**: identifica que a finalidade deste arquivo é ser um objeto de configuração de cliente (conhecido como kubeconfig), utilizado por ferramentas como o kubectl para se comunicar com a API do Kubernetes;  <br>

* **clusters**: uma lista que contém todos os clusters Kubernetes aos quais você tem acesso e as instruções técnicas de como chegar até eles;  
    * **cluster**: bloco de parâmetros técnicos do cluster;  
    * **certificate-authority-data**: o certificado da Autoridade Certificadora (CA) do cluster, codificado em formato base64. O seu cliente (como o kubectl) usa isso para validar a identidade do servidor da API e garantir que a conexão segura (HTTPS) está sendo feita com o cluster legítimo, prevenindo interceptações;  
    * **server**: a URL (endereço IP e porta) onde o servidor da API do Kubernetes (API Server) está rodando e escutando as requisições.
<br>
 
* **users**: credenciais utilizadas para autenticação (certificados, token ou plugin);  
    * **name**: identificador local do usuário (neste caso, kubernetes-admin);  
    * **user**: o bloco que armazena os métodos de autenticação associados a este usuário;  
    * **client-certificate-data**: o certificado digital do próprio usuário codificado em Base64. O servidor da API do Kubernetes lê este certificado para identificar quem está fazendo a requisição e validar se ele possui as permissões necessárias.  
<br>

* **contexts**: associação entre um cluster, um usuário e um namespace padrão;  
    * **context**: o bloco que mapeia as referências;  
    * **user**: aponta para o nome do usuário definido na seção users (kubernetes-admin);  
    * **name**: o identificador único deste contexto (kubernetes-admin@kubernetes);
    * **namespace**: esse campo não é padrão, mas se for adicionado, o namespace nesse campo será o namespace padrão.  
<br>

* **current-context**: define qual dos contextos definidos na lista contexts está ativo no momento. Quando você digita um comando como kubectl get pods no terminal sem especificar um cluster ou usuário, o sistema usa o contexto definido aqui (kubernetes-admin@kubernetes) como o ambiente padrão.  
<br>

**KUBECONFIG=/etc/kubernetes/kubelet.conf**  
A variável **KUBECONFIG=/etc/kubernetes/kubelet.conf** define que o kubectl utilizará o arquivo /etc/kubernetes/kubelet.conf como configuração para se autenticar no cluster Kubernetes.  

Eu consigo configurar essa variável nos nodes workers com o comando **`export KUBECONFIG=/etc/kubernetes/kubelet.conf`**, porém, por questões de segurança, eu conseguirei visualizar apenas informações do meu próprio nó, como nos exemplos abaixo:  

* `kubectl describe nodes <node>`  
* `kubectl get pods --all-namespaces --field-selector spec.nodeName=<node>`  

**Obs**: os comandos acima foram executados no nó worker.  
<br>

**KUBECONFIG=/etc/kubernetes/admin.conf**  
A variável **KUBECONFIG=/etc/kubernetes/admin.conf** define que o kubectl utilizará o arquivo /etc/kubernetes/admin.conf como sua configuração para acessar o cluster Kubernetes.  

O arquivo **admin.conf** é um kubeconfig criado automaticamente pelo kubeadm durante a criação do cluster, ele contém todas as informações necessárias para que um cliente Kubernetes (kubectl) se conecte à API Server.  

## Trabalhando com Alta disponibilidade (HA).
Um cluster Kubernetes em HA (High Availability ou Alta Disponibilidade) é um cluster configurado para continuar funcionando mesmo quando um ou mais componentes apresentam falhas, reduzindo o risco de indisponibilidade das aplicações.  

O objetivo principal é evitar que a falha de um único servidor interrompa o funcionamento de todo o cluster.  

**Entendendo opções de Alta disponibilidade (HA).**  

* Stacked Control plane nodes exigem menos infraestrutura, pois os membros do etcd e os nós de Control Plane estão no mesmo servidor;  

    * O Control Plane e os membros do etcd são executados juntos no mesmo nó;  
    * Para uma proteção ideal, são necessários no mínimo 3 nós de Control Plane empilhados;  

* Um cluster etcd externo exige mais infraestrutura, pois os nós de Control Plane e os membros do etcd ficam separados;  

    * O serviço etcd é executado em nós externos; portanto, isso exige o dobro do número de nós;  

**Requerimentos para uma configuração de HA.**  

* Em um cluster Kubernetes de alta disponibilidade (HA), é necessário um balanceador de carga para distribuir a carga de trabalho entre os nós do cluster;  
* O balanceador de carga pode ser fornecido externamente por meio de software de código aberto ou de um dispositivo (appliance) de balanceamento de carga;  

⚠️ o conhecimento sobre a configuração de um balanceador de carga no Linux não é exigido no exame CKA;  
