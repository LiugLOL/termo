# Termo CLI

Uma implementação do jogo **Termo** em C++, executada diretamente no terminal e com suporte aos modos Solo, Dueto e Quarteto.

> **Estado atual:** funcional, porém aguardando uma futura refatoração.
>
> Este foi meu primeiro projeto utilizando orientação a objetos em C++. Ele registra uma etapa importante do meu aprendizado e, por isso, o código atual foi mantido mesmo contendo decisões que hoje eu estruturaria de outra forma.

## Sobre o projeto

O projeto surgiu enquanto eu estudava C++ para programação competitiva. Como já gostava de jogar Termo, usei o jogo como forma de praticar vetores, strings, leitura de arquivos e, posteriormente, meus primeiros conceitos de orientação a objetos.

A versão atual é jogável e implementa as principais regras do jogo, mas ainda concentra diferentes responsabilidades no mesmo arquivo e não possui testes automatizados. Uma refatoração futura pretende preservar o comportamento existente enquanto melhora a arquitetura e a manutenção do código.

## Funcionalidades atuais

- Modos **Solo**, **Dueto** e **Quarteto**
- Palavras de cinco letras carregadas por meio de `palavras.txt`
- Validação dos palpites pelo dicionário
- Feedback colorido no terminal:
  - verde: letra correta na posição correta
  - amarelo: letra existente em outra posição
  - vermelho: letra ausente
- Tratamento de letras repetidas durante a comparação
- Normalização básica de acentos e cedilha
- Quantidade de tentativas adaptada ao modo escolhido
- Suporte a cores ANSI no Windows

## Como compilar

### Linux e macOS

```bash
g++ -std=c++11 newTermo.cpp -o termo
```

### Windows com MinGW

```bash
g++ -std=c++11 newTermo.cpp -o termo.exe -static-libgcc -static-libstdc++
```

## Como jogar

1. Compile o arquivo `newTermo.cpp`.
2. Mantenha o executável e `palavras.txt` na mesma pasta.
3. Execute o programa.
4. Escolha entre Solo, Dueto ou Quarteto.
5. Digite palavras de cinco letras e use as cores como pistas.

Exemplo de execução:

```text
Tentativa 1 de 6 - Insira seu chute: cenas
 | C E N A S |
```

## Estrutura atual

A implementação está concentrada em `newTermo.cpp` e utiliza três classes principais:

| Classe | Responsabilidade atual |
|---|---|
| `PalavraSecreta` | Armazena uma palavra sorteada e seu estado de acerto |
| `Palpite` | Armazena o chute, o estado de cada letra e imprime o resultado |
| `JogoTermo` | Gerencia o dicionário, as palavras da partida, a validação e a comparação |

Também existem funções auxiliares para normalização de texto, escolha aleatória de palavras e configuração das cores ANSI.

## Algoritmo de comparação

A avaliação de cada palpite é feita em duas passagens para tratar corretamente letras repetidas:

1. As letras na posição correta são marcadas em verde e suas posições são consumidas.
2. As letras restantes procuram correspondências ainda disponíveis e são marcadas em amarelo quando encontradas.
3. As demais letras são marcadas em vermelho.

## Limitações conhecidas

A versão atual ainda possui algumas limitações esperadas de um primeiro projeto com orientação a objetos:

- toda a aplicação está concentrada em um único arquivo-fonte
- regras do jogo, entrada e saída do terminal estão acopladas
- algumas classes acumulam mais de uma responsabilidade
- não existem testes automatizados
- tratamento de erros de arquivo e entradas inválidas ainda é limitado
- existem trechos e estruturas que podem ser simplificados ou removidos

## Refatoração planejada

A futura refatoração deverá incluir:

- separação entre regras do jogo e interface de terminal
- divisão do código em arquivos e módulos menores
- API mais clara para a lógica do jogo
- validação mais robusta de entradas e arquivos
- geração aleatória mais segura e testável
- remoção de estados e métodos não utilizados
- testes automatizados para comparação, palavras repetidas e modos de jogo
- melhoria de nomes, tipagem e organização geral

A intenção não é apagar esta versão, mas usá-la como referência para demonstrar minha evolução desde o primeiro contato com POO em C++.

## Requisitos

- Compilador com suporte a C++11 ou superior
- Arquivo `palavras.txt` com uma palavra de cinco letras por linha

## Tecnologias

- C++
- STL: `vector`, `string`, `fstream`
- Códigos ANSI para cores no terminal
- WinAPI apenas para habilitar ANSI no Windows

## Licença

Este projeto foi desenvolvido para estudo e aprendizado pessoal.
