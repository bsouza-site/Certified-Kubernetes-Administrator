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



