# Algoritmo: adicionar tarefa

```text
ALGORITMO AdicionarTarefa

VAR
    NomeTarefa: CARACTERE

INICIO
    ESCREVA("Digite o nome da tarefa:")
    LEIA(NomeTarefa)

    SE NomeTarefa = "" ENTAO
        ESCREVA("O nome da tarefa não pode ficar vazio.")
    SENAO
        ADICIONE NomeTarefa À ListaTarefas
        ESCREVA("Tarefa adicionada.")
    FIMSE
FIM
```
