# Estrutura do cluster e backup do etcd.  
## Estrutura de arquivos em um cluster Kubernetes.  
Neste ponto, devemos entender a estrutura de arquivos em um cluster Kubernetes.  

**/etc/kubernetes**  

* **Localização**: /etc/kubernetes  
* **Descrição**: este diretório contém arquivos de configuração importantes para o funcionamento do cluster Kubernetes.  

* **Detalhes avançados**:  
    * **kubelet.conf**: este arquivo é um kubeconfig que permite ao kubelet se comunicar com o kube-apiserver. Ele define as credenciais e a localização do servidor API.  
    * **controller-manager.conf** e **scheduler.conf**: são arquivos usados pelos componentes **kube-controller-manager** e **kube-scheduler** para se conectarem ao kube-apiserver.  
    * **admin.conf**: é um kubeconfig que concede privilégios de administrador para o usuário ou componente que o utiliza. É frequentemente usado pelo kubectl.  
    * **pki/**: este subdiretório contém os certificados e chaves TLS usados para a comunicação segura no cluster.  

Abaixo, um diagrama de um cluster e todos os seus componentes.  
<div align="center"><img width="801" height="405" alt="image" src="https://github.com/user-attachments/assets/126d811a-404e-4648-9609-f5ac6a7592ef" /></div>

* **Para visualizar a configuração do seu cluster, execute**: `kubectl config view`  
<br>

**/etc/kubernetes/pki/etcd**  
O diretório **/etc/kubernetes/pki/etcd/** armazena os certificados e chaves TLS utilizados pelo etcd, permitindo a comunicação segura entre o servidor do etcd, o API Server e outros membros do cluster.  

Esse diretório é utilizado para autenticar e criptografar conexões como:  

* **kube-apiserver > etcd**  
* **etcd > etcd** (em clusters com múltiplos Control planes)  
* **Ferramentas de administração** (como etcdctl, utilizando certificados de cliente)  

Em resumo, **/etc/kubernetes/pki/etcd/** é o repositório dos certificados e chaves TLS exclusivos do etcd, responsáveis por garantir a autenticação e a criptografia de todas as comunicações envolvendo o banco de dados do Kubernetes.  

Caso não consiga encontrar as informações do etcd, uma forma de visualizar as informações de configuração é fazendo a leitura do Pod do **etcd**, para isso, utilize:  

* `kubectl describe pod etcd-cluster1-control-plane -n kube-system`
<div align="center"><img width="652" height="401" alt="image" src="https://github.com/user-attachments/assets/7f6335ee-0d5f-4ede-b9c7-fad7229f30eb" /></div>

Utilizando o comando anterior, também é possível visualizar os arquivos que são montados no cluster:  
<div align="center"><img width="435" height="57" alt="image" src="https://github.com/user-attachments/assets/bced16a8-e634-4e0e-843f-2f9d216deb3c" /></div>
<br>

**/etc/kubernetes/manifests**  

* **Localização**: /etc/kubernetes/manifests  
* **Descrição**: neste diretório, você encontrará manifestos YAML que descrevem pods que devem ser executados diretamente pelo kubelet no nó em que ele reside.  

* **Detalhes avançados**:
    * os manifestos neste diretório são usados principalmente para iniciar componentes principais do Kubernetes, como o **kube-apiserver**, **kube-controller-manager**, **kube-scheduler** e **etcd**.  
    * As alterações nos manifestos neste diretório refletem diretamente na configuração do cluster e podem ser uma maneira avançada de personalizar a inicialização dos componentes principais.  
    * Ao editar os arquivos nesse diretório, o Kubernetes já aplica a configuração, sem precisar reiniciar nenhum serviço.  
<br>

**/var/lib/etcd**  

* **Localização**: /var/lib/etcd  
* **Descrição**: este diretório é o local onde o banco de dados etcd é armazenado. O **etcd** é uma parte crítica do Kubernetes e armazena o estado do cluster.  

* **Detalhes avançados**:  

    * os dados no diretório **/var/lib/etcd** devem ser tratados com extremo cuidado, pois qualquer alteração ou perda pode causar falhas graves no cluster.  
    * É importante fazer backup regular do banco de dados **etcd** para garantir a recuperação em caso de falha.  
    * Em caso de prova CKA, possivelmente, será solicitado um backup ou um restore do banco etcd.  
<br>

## Backup do etcd.
Todos os objetos do Kubernetes são armazenados no etcd. Fazer backup periódico dos dados do cluster etcd é importante para recuperar clusters Kubernetes em cenários de desastre, como a perda de todos os nós do plano de controle. O arquivo de snapshot contém todo o estado do Kubernetes e informações críticas. Para manter os dados sensíveis do Kubernetes em segurança, criptografe os arquivos de snapshot.  

É possível fazer backup de um cluster etcd de duas maneiras: por meio de snapshots integrados do etcd e por meio de snapshots de volume. Veja mais informações na documentação **[operating etcd clusters for Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)**.  

Para laboratório, crie ao menos 2 contêineres para representar o estado atual.  
<div align="center"><img width="562" height="63" alt="image" src="https://github.com/user-attachments/assets/e76b73c9-2c35-4fe7-8355-32322f5fc9fd" /></div>

**etcdctl**  
No Control plane, é necessário instalar o pacote **etcdctl**, para isso, instale o pacote **etcd-client** em sistemas Debian.  

Para instalação em sistemas Red Hat, execute os passos abaixo:  

* **Baixe o pacote**: `wget https://github.com/etcd-io/etcd/releases/download/v3.7.0/etcd-v3.7.0-linux-amd64.tar.gz`  
* **Extraia os arquivos**: `tar -xvf etcd-v3.7.0-linux-amd64.tar.gz`  
* **Mova os arquivos para algum diretório no seu $PATH**:  
    * `mv etcd /usr/local/bin`  
    * `mv etcdctl /usr/local/bin`  
    * `mv etcdutl /usr/local/bin`  

**etcdutl**  
O **etcdutl** é uma ferramenta de linha de comando introduzida pelo projeto etcd para executar operações administrativas e de manutenção no banco de dados etcd.  

Nas versões mais recentes do etcd (3.5+), o projeto passou a separar as responsabilidades entre duas ferramentas:  

* **etcdctl**: operações que se comunicam com um servidor etcd em execução;  
* **etcdutl**: operações realizadas diretamente sobre os arquivos de dados do etcd ou tarefas administrativas específicas.  

Essa separação torna as ferramentas mais organizadas e reduz o risco de executar comandos administrativos no servidor em produção.  

**Diferença entre etcdctl e etcdutl.**  
<div align="center"><img width="569" height="101" alt="image" src="https://github.com/user-attachments/assets/00474b73-027f-47fb-911a-a4f2d65522d8" /></div>

**Por que usar o etcdutl nas versões novas do Kubernetes?**  
O Kubernetes utiliza o etcd como banco de dados, mas acompanha a evolução do projeto etcd. Nas versões mais recentes do etcd:  

* Algumas funcionalidades que antes estavam no **etcdctl** foram movidas para o **etcdutl**.  
* O **etcdctl** ficou focado na administração de um cluster em execução.  
* O **etcdutl** ficou responsável pelas operações offline.  

Por isso, a documentação atual do Kubernetes e do etcd passou a utilizar o etcdutl para determinadas tarefas.  
<br>

**crictl**  
O **crictl** (Container Runtime Interface CLI) é uma ferramenta de linha de comando usada para interagir diretamente com o Container Runtime Interface (CRI) do Kubernetes. Ela permite inspecionar, depurar e gerenciar containers e pods sem depender do kubectl.  

O **crictl** é especialmente útil para administradores de clusters Kubernetes, pois se comunica diretamente com o runtime de containers (como containerd ou CRI-O), sendo uma das principais ferramentas para troubleshooting em nós (nodes).  

Abaixo, os principais comandos para trabalhar com o crictl:

* **Ver os pods em execução**: `crictl pods`  
* **Listar todos os containers**: `crictl ps -a`  
* **Ver imagens de container existentes no sistema**: `crictl images`  
* **Listar apenas os Ids das imagens**: `crictl images -q`  
* **Remove imagens que não estão sendo usadas**: `crictl rmi --prune`  
* **Remover uma imagem**: `crictl rmi`  
* **Ver logs de containers**: `crictl logs **<container_id>**`  
* **Ver detalhes de um Pod**: `crictl inspect **<container_id>**`  
* **Ver estatísticas de uso dos containers**: `crictl stats`  
* **Ver estatísticas de uso dos Pods**: `crictl statsp`  
* **Baixar uma imagem de container**: `crictl pull`  

**/etc/crictl.yaml**  
O arquivo **/etc/crictl.yaml** é o arquivo de configuração do crictl. Ele serve principalmente para informar ao **crictl** qual Container Runtime ele deve acessar e através de qual socket. Uma boa configuração para esse arquivo pode ser:  
<div align="center"><img width="486" height="75" alt="image" src="https://github.com/user-attachments/assets/21c16066-a88e-4cef-908b-ea0e5bb4e3a5" /></div>

**Iniciando o backup do etcd.**  
Os comandos nos próximos passos irão solicitar informações como **cacert**, **cert**, **key**, **endpoints**... para visualizar essas informações no seu cluster atual, execute **`kubectl describe pod etcd-nodename -n kube-system`**  

Essas informações também podem ser visualizadas com o comando **`ps aux | grep etcd`**  
Agora, execute os comandos abaixo para iniciar o backup do etcd.  

* **Listar os membros do cluster (opcional):** `ETCDCTL_API=3 etcdctl member list --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key`  

* **Ver a saúde do endpoint (opcional)**: `ETCDCTL_API=3 etcdctl endpoint health --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key`  

* **Fazer o backup no arquivo snapshotdb**: `ETCDCTL_API=3 etcdctl snapshot save snapshotdb --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key`  

* **Verificar o status do snapshot**: `ETCDCTL_API=3 etcdctl snapshot status snapshotdb --write-out=table`  
<div align="center"><img width="452" height="90" alt="image" src="https://github.com/user-attachments/assets/a2b24a52-cc6b-42d3-9d95-b72a587757a1" /></div>

Se TOTAL KEYS for 0 ou o comando apresentar erros, seu snapshot está corrompido. Execute o backup novamente antes de considerar a questão concluída.  

⚠️ em relação aos comandos acima, só será necessário incluir a variável **ETCDCTL_API=3** se você estiver usando o etcdctl inferior a 3.0... veja a versão do etcdctl com o comando **`etcdctl --version`**... se estiver usando uma versão superior, não precisa incluir essa informação.  

Abaixo, um breve resumo dos parâmetros utilizados:  

* **--endpoints**: endereço do servidor etcd ao qual o cliente vai se conectar... se o etcd estiver instalado no mesmo servidor do Control plane, pode ser 127.0.0.1:2379 ou o endereço do servidor;  
* **--cacerts**: certificado da autoridade certificadora (CA) usada para validar o certificado TLS do servidor etcd;  
* **--cert**: certificado do cliente apresentado durante a conexão TLS para autenticação mútua (mTLS);  
* **--key**: chave privada correspondente ao certificado informando em **--cert**

## Restore do etcd.
Para iniciar o restore do etcd, remova todos os pods que foram criados manualmente e retire o arquivo **pod-estatico.yaml** de /etc/kubernetes/manifests para remover o pod estático.  

Além disso, é necessário mover o arquivo de manifesto do servidor do **etcd**. Como é estático, o seu pod será recriado, mesmo se você os excluir.  

* `mv /etc/kubernetes/manifests/etcd.yaml /tmp/`  

Assim que os manifestos forem movidos, o pod do etcd será encerrado em poucos segundos. Agora, realize os passos para o restore do etcd.  

* **Realize o restore**: `ETCDCTL_API=3 etcdctl snapshot restore snapshotdb --data-dir=/var/lib/etcd-BKP --name=controlplane --initial-cluster=controlplane=https://127.0.0.1:2380  --initial-advertise-peer-urls=https://127.0.0.1:2380`  

**Obs:** o **/var/lib/etcd-BKP** é o local que o restore foi realizado. Após isso, faça o backup do etcd atual e coloque o etcd-BKP como etcd atual.  

* `mv /var/lib/etcd /var/lib/etcd-OLD`  
* `mv /var/lib/etcd-BKP /var/lib/etcd`  
* **Volte o etcd.yaml**: `mv etcd.yaml /etc/kubernetes/manifests/`  

Após isso, os pods voltaram a funcionar corretamente.  
<div align="center"><img width="679" height="428" alt="image" src="https://github.com/user-attachments/assets/36b786a9-5e3c-423b-a03f-a363da82c7f6" /></div>

### Processo de backup usando etcdctl versão 3.7.0.
Em outro cluster que eu tenho, o processo de backup mudou ligeiramente pois o etcdctl está na versão **3.7.0** (mais atualizado que o outro processo). Siga os passos abaixo:  

* **Crie alguns Pods que serão o "backup":**
    * `kubectl run pod-nginx-3 --image=nginx:latest`  
    * `kubectl run pod-nginx-1 --image=nginx:latest`  
    * `kubectl run pod-nginx-2 --image=nginx:latest`  
    * `kubectl create deploy webserver --image=nginx --replicas=10`  

* **Faça o backup no arquivo bkpdb**: `etcdctl snapshot save **bkpdb** **--endpoints**=https://127.0.0.1:2379 **--cacert**=/etc/kubernetes/pki/etcd/ca.crt **--cert**=/etc/kubernetes/pki/etcd/server.crt **--key**=/etc/kubernetes/pki/etcd/server.key`  

* **Para ver o status, é necessário usar o etcdutl**: `etcdutl snapshot status bkpdb --write-out=table`  
<div align="center"><img width="531" height="84" alt="image" src="https://github.com/user-attachments/assets/2cab9138-5dec-4f54-bf64-5c83c0dc1ea8" /></div>

**Restore do etcd.**  
Para iniciar o restore do etcd, retire todos os manifestos do Kubernetes do seu diretório com o comando **`mv /etc/kubernetes/manifests/* .`**  

* **Agora, faça o restore do backup**: `etcdutl snapshot restore bkpdb --data-dir=/var/lib/etcd-NEW`  
* **Mova o etcd atual para outro diretório**: `mv /var/lib/etcd .`  
* **Inclua o novo etcd**: `mv /var/lib/etcd-NEW /var/lib/etcd`  
* **Volte os arquivos de manifesto do Kubernetes**: `mv *.yaml /etc/kubernetes/manifests/`  

Após esses passos, os Pods que tinham sido removidos, foram restaurados.  
<div align="center"><img width="567" height="261" alt="image" src="https://github.com/user-attachments/assets/d2a73662-d21d-47bf-a450-77b0c58018f1" /></div>
