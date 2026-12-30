# Logging, Monitoring e Troubleshooting.
## metrics-server.
O metrics-server é uma fonte escalável e eficiente de métricas de recursos de contêineres para pipelines de escalonamento automático integrados ao Kubernetes.  

O metrics-server coleta métricas de recursos do kubelet e as expõe no servidor de APIs do Kubernetes por meio da API de Métricas para uso pelo Horizontal Pod Autoscaler e pelo Vertical Pod Autoscaler. A API de Métricas também pode ser acessada pelo Kubernetes **`kubectl top`**, facilitando a depuração de pipelines de escalonamento automático.  
<br>

**Instalação.**  

* **Para instalar, execute**: `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`  

Acesse o arquivo de Deployment com o comando **`kubectl edit deployment metrics-server -n kube-system`** e inclua a linha **--kubelet-insecure-tls**  
<div align="center"><img width="625" height="132" alt="image" src="https://github.com/user-attachments/assets/6efb17ba-9c1a-4a52-8812-086eefa64925" /></div>

* **Aplique novamente o rollout da implantação**: `kubectl rollout restart deployment metrics-server -n kube-system`  

Verifique se o pod do metrics-server se encontra **Running**  
<div align="center"><img width="600" height="41" alt="image" src="https://github.com/user-attachments/assets/fb8626c2-d03f-4d86-9dcc-4ed7401dfe7b" /></div>

Após isso, é possível utilizar os comandos **`kubectl top nodes`** e **`kubectl top pods`**  
<br>

**kubectl top nodes**  
O comando **`kubectl top nodes`** apresenta informações do consumo de memória RAM e CPU por parte dos nodes.  
<div align="center"><img width="567" height="78" alt="image" src="https://github.com/user-attachments/assets/01739415-880f-451a-aac9-43381c5a4a44" /></div>
<br>

**kubectl top pods**  
O comando **`kubectl top pods`** apresenta informações do consumo de memória RAM e CPU por parte dos pods.  
<div align="center"><img width="598" height="210" alt="image" src="https://github.com/user-attachments/assets/ff60eee0-2fd4-487f-bfd5-c2da122d9ab2" /></div>

Para visualizar informações específicas de containers, utilize o parâmetro **--containers**  

* `kubectl top pods **tigera-operator-6c7c67949d-8cxgw** -n tigera-operator **--containers**`  

É possível filtrar as informações dos comandos **`kubectl top pods`** e **`kubectl top nodes`** com os parâmetros **--sort-by=cpu** e **--sort-by=memory**  
<br>

## Logs e eventos.
**kubectl logs**  
O **`kubectl logs`** é o comando do Kubernetes usado para visualizar os logs gerados por Pods e containers que rodam dentro de Pods. Ele é essencial para debug de aplicações, análise de erros e verificação de comportamento em tempo real.  

* **Para ver o log de um pod do NGINX (exemplo), execute**: `kubectl logs nginx`  
* **Para ficar acompanhando os logs na tela**: `kubectl logs nginx -f (--follow)`  
* **Para ver os logs de um container específico**: `kubectl logs nginx -c (--container)`  
<br>

**kubectl events**  
O comando **`kubectl events`** é uma ferramenta da linha de comando do Kubernetes usada para listar e monitorar os eventos do cluster.  

Eventos são registros de coisas que aconteceram no cluster - como a criação de um Pod, a falha ao baixar uma imagem, a reinicialização de um container ou a falta de recursos para agendar um processo. Eles funcionam como o "diário de bordo" do Kubernetes. Abaixo, algumas opções do comando **`kubectl events`**:  

* **Listar eventos de todos os namespaces**: `kubectl events -A`  
* **Acompanhar os eventos em tempo real**: `kubectl events -w (--watch)`  
* **Ver apenas avisos e erros**: `kubectl events --types=Normal,Warning`  
* **Ver eventos de um Pod**: `kubectl events --for pod/`
<br>

## Troubleshooting.
**kubectl cluster-info**  
O comando **`kubectl cluster-info`** serve para verificar e exibir informações básicas sobre o cluster Kubernetes ao qual o kubectl está conectado. Ele mostra principalmente:  

* **Kubernetes Control Plane**: endereço da API Server;  
* **CoreDNS**: endereço do serviço de DNS do cluster, quando disponível;  
* Outros serviços do cluster podem aparecer dependendo da configuração.  

Muito útil também é o comando **`kubectl cluster-info dump`**. Ele é usado para coletar informações detalhadas sobre o estado do cluster Kubernetes, principalmente para diagnóstico e troubleshooting.  

**kube-system**  
É importante, em um momento de troubleshooting, verificar se todos os Pods no namespace **kube-system** estão Running, pois esse namespace é reservado para componentes internos e serviços essenciais do próprio cluster.  
