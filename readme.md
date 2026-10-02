# Estruturas de Dados em Java

Projeto acadêmico desenvolvido em equipe, com implementações de pilhas, filas e listas em Java, incluindo estruturas estáticas e dinâmicas.

O repositório reúne implementações das estruturas, aplicações práticas e rotinas de comparação de desempenho.

## Contexto e contribuição

O projeto foi desenvolvido como parte de um trabalho acadêmico sobre estruturas de dados.

Minha principal contribuição, como Enzo Fernandes Paulino, foi a implementação das estruturas de dados. Também participei, em menor proporção, da documentação e da escrita do artigo associado ao projeto.

As aplicações e rotinas de comparação de desempenho fazem parte do trabalho coletivo e não representam exclusivamente minha contribuição.

## Equipe

- [Enzo Fernandes Paulino](https://github.com/EnzoFernaszz)
- [Enzo Sá](https://github.com/enzomedeiros0109)

## Organização do repositório

- `src/tads/`: implementações das estruturas de dados.
- `src/analiseComparativa/`: rotinas de geração de dados e comparação de desempenho.
- `src/aplicacoes/`: aplicações práticas e exemplos.
- `dados/`: arquivos de dados utilizados nas análises.

## Requisitos e configuração

O projeto foi desenvolvido com **JDK 21**. As instruções abaixo descrevem a configuração utilizada no IntelliJ IDEA.

1. Instale o JDK 21.
2. Baixe ou clone este repositório.
3. No IntelliJ IDEA, crie um projeto Java vazio.
4. Selecione o JDK 21 e o sistema de build **IntelliJ**.
5. Copie o conteúdo da pasta `src` deste repositório para a pasta `src` do projeto recém-criado, preservando as subpastas e as declarações de pacote.

Para rotinas que leem ou gravam arquivos, confira os caminhos definidos no código e a localização da pasta `dados`.

## Como executar

O projeto não possui um ponto de entrada único. Abra a classe desejada e execute seu método `main`, quando disponível.

### Aplicações práticas

Localizadas em `src/aplicacoes/`:

- `EscolonadorDeProcessos.java`: escalonador de processos.
- `SimulacaoAtendimento.java`: simulação de atendimento.
- `GerenciadorDeHistorico.java`: gerenciamento de histórico.
- `DuplamenteEncadeadaRecursiva.java` e `SimplesmenteEncadeadaRecursiva.java`: exemplos de operações recursivas em listas. Essas classes não possuem método `main`.

### Comparações de desempenho

Localizadas em `src/analiseComparativa/comparacoes/`:

- **Listas:** `EstaticaVsDuplaEncadeada.java` e `EstaticaVsSimplesEncadeada.java`.
- **Pilhas:** `EstaticaVsDinamica.java`.

### Rotinas individuais de geração de dados

Localizadas em `src/analiseComparativa/individuais/`:

- **Filas:** `FilaEstaticaDados.java` e `FilaDinamicaDados.java`.
- **Pilhas:** `PilhaEstaticaDados.java` e `PilhaDinamicaDados.java`.
- **Listas:** classes nas subpastas `encadeadas` e `estaticas`.

## Escopo e limitações

- Este é um projeto acadêmico voltado ao estudo de estruturas de dados.
- Algumas classes demonstram operações específicas e não podem ser executadas diretamente.
- As rotinas de comparação de desempenho devem ser interpretadas considerando os dados de entrada, a metodologia e o ambiente de execução. Seus resultados não estabelecem que uma estrutura seja sempre superior a outra.
- As rotinas de geração de dados e comparação de desempenho não substituem testes de correção das operações.
