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

* **RESTARTS**: quantas vezes os containers reiniciaram;  
* **AGE**: tempo desde a criação do Pod;  
* **IP**: IP interno do Pod;  
* **NODE**: node em que o Pod está executando;  
* **NOMINATED NODE**: node “pré-selecionado” pelo scheduler;  
* **READINESS GATES**: condições extras para considerar o Pod pronto.  

**Utilizando kubectl get pods e o kubectl describe pods.**  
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

