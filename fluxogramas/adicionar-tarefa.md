# Fluxograma: adicionar tarefa

O fluxograma abaixo mostra o processo de adicionar uma tarefa e verificar se o nome foi preenchido.

```mermaid
flowchart TD
    A([Início]) --> B[/Digite o nome da tarefa/]
    B --> C[/Leia NomeTarefa/]
    C --> D{NomeTarefa está vazio?}
    D -- Sim --> E[Mostre mensagem de erro]
    D -- Não --> F[Adicione a tarefa à lista]
    E --> G([Fim])
    F --> G
```
