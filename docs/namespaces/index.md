# Namespaces e Multipods.
## Namespaces.
No Kubernetes, Namespaces são um mecanismo de isolamento lógico dentro de um mesmo cluster, usados para organizar, segregar e controlar recursos.  

Eles não criam clusters separados, mas dividem um cluster grande em “ambientes” independentes do ponto de vista lógico.  

**Quando usar vários namespaces?**  
Os namespaces são projetados para uso em ambientes com muitos usuários distribuídos em várias equipes ou projetos. Para clusters com alguns ou dezenas de usuários, você não precisa criar ou se preocupar com namespaces. Comece a usar namespaces quando precisar dos recursos que eles oferecem.  

Os namespaces definem um escopo para os nomes. Os nomes dos recursos precisam ser únicos dentro de um namespace, mas não entre namespaces diferentes. Os namespaces não podem ser aninhados uns dentro dos outros e cada recurso do Kubernetes só pode pertencer a um namespace.  
Os namespaces são uma forma de dividir os recursos do cluster entre vários usuários (através de **[quotas de recursos](https://kubernetes.io/docs/concepts/policy/resource-quotas/)**).

Não é necessário usar vários namespaces para separar recursos ligeiramente diferentes, como versões diferentes do mesmo software: use **[labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)** para distinguir recursos dentro do mesmo namespace.  
