# Algoritmo: concluir tarefa

```text
ALGORITMO ConcluirTarefa

VAR
    NomeProcurado: CARACTERE
    TarefaEncontrada: LOGICO

INICIO
    TarefaEncontrada <- FALSO

    ESCREVA("Digite o nome da tarefa que deseja concluir:")
    LEIA(NomeProcurado)

    PARA CADA Tarefa EM ListaTarefas FACA
        SE Tarefa.Nome = NomeProcurado ENTAO
            Tarefa.Status <- "Concluída"
            TarefaEncontrada <- VERDADEIRO
        FIMSE
    FIMPARA

    SE TarefaEncontrada = VERDADEIRO ENTAO
        ESCREVA("Tarefa concluída.")
    SENAO
        ESCREVA("Tarefa não encontrada.")
    FIMSE
FIM
```
