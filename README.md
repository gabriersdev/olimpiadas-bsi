# Olimpíadas BSI (`olimpiadas-bsi`)

Repositório de soluções em **Java** para exercícios de programação competitiva do curso de Bacharelado em Sistemas de Informação (BSI), acompanhado de instruções de referência para padronização e revisão de código.

---

## Exercícios Implementados (`src/`)

| Arquivo | Descrição |
| :--- | :--- |
| `src/AlbumDaCopa.java` | Calcula quantas figurinhas faltam para completar um álbum de `N` espaços a partir de `M` figurinhas compradas (considerando repetições). |
| `src/SeraQueCabe.java` | Verifica se dois cilindros de raios `R1` e `R2` cabem verticalmente em um elevador retangular de dimensões `L × C`, exibindo `S` ou `N`. |
| `src/SmurfsDaSegundona.java` | Conta quantos pares válidos de chuteiras (mesmo tamanho, um pé direito `D` e um pé esquerdo `E`) podem ser formados a partir de uma lista de `N` chuteiras. |

---

## Instruções de Padronização (`ai-instructions/`)

O diretório `ai-instructions/` reúne referências de estilo e fluxo utilizadas no apoio à escrita e revisão dos exercícios:

- `example.java`: exemplo de estrutura e estilo de código adotado.
- `generate-base-scripts.md`: convenções para criação do esqueleto base dos arquivos Java.
- `instructions-for-generate-code.md`: diretrizes de declaração de variáveis, nomenclatura em inglês e uso de tipos primitivos/arrays.
- `verification-scripts-and-refactor.md`: checklist de verificação de aderência ao enunciado e revisão lógica.

---

## Pré-requisitos

- **JDK (Java Development Kit)** instalado e configurado no `PATH` (`javac` e `java`)
- Opcionalmente, **IntelliJ IDEA** (o projeto inclui o descritor de módulo `olimpiadas.iml`)

---

## Como Compilar e Executar

A partir da raiz do repositório, compile o arquivo desejado e execute a classe correspondente:

```bash
javac -d out src/AlbumDaCopa.java
java -cp out AlbumDaCopa
```

Substitua `AlbumDaCopa` por `SeraQueCabe` ou `SmurfsDaSegundona` para executar os demais exercícios.

---

## Estrutura do Projeto

```text
olimpiadas-bsi/
├── ai-instructions/   # Diretrizes de geração, revisão e exemplo de código Java
├── src/               # Soluções em Java dos exercícios
├── olimpiadas.iml     # Configuração de módulo Java (IntelliJ IDEA)
└── .gitignore
```
