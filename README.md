# 📚 MyArrayList - Implementação de Lista Sequencial em Java

---

## 🚀 Visão Geral

Este projeto consiste na modelagem de um **Tipo Abstrato de Dados (TAD) de Lista Sequencial** utilizando a linguagem Java, com base em arrays estáticos.

O objetivo principal é compreender, na prática, como estruturas de dados fundamentais funcionam internamente — especialmente aquelas que, em alto nível, são abstraídas por bibliotecas prontas como `ArrayList`.

Aqui, toda a lógica é construída manualmente, permitindo o entendimento profundo de:

* Manipulação de memória
* Controle de índices
* Deslocamento de elementos (shift)
* Organização sequencial de dados

---

## 🧠 Objetivo Acadêmico

Este trabalho tem como finalidade desenvolver competências essenciais em Estruturas de Dados, incluindo:

* Implementação manual de listas
* Entendimento da diferença entre capacidade e tamanho lógico
* Manipulação eficiente de arrays
* Compreensão de custos computacionais (complexidade)

Além disso, o projeto prepara o aluno para desafios futuros envolvendo estruturas mais avançadas como listas encadeadas, pilhas e filas.

---

## 🏗️ Estrutura da Classe

A classe principal do projeto é:

```java
public class MyArrayList
```

Ela contém dois atributos fundamentais:

```java
private int[] items;
private int size;
```

### 🔹 items

Array responsável por armazenar os elementos da lista.

### 🔹 size

Representa a quantidade de elementos atualmente presentes na lista.

💡 Importante:

* `items.length` → capacidade total
* `size` → quantidade de elementos válidos

---

## ⚙️ Funcionalidades Implementadas (Esqueleto)

A classe contém os seguintes métodos organizados por categoria:

### ➕ Inserção

* `addFirst(int value)`
* `addLast(int value)`
* `insertAt(int index, int value)`
* `addSorted(int value)`

Responsáveis por inserir elementos em diferentes posições da lista.

---

### ❌ Remoção

* `removeFirst()`
* `removeLast()`
* `removeAt(int index)`
* `remove(int value)`

Permitem a remoção de elementos com base em posição ou valor.

---

### 🔍 Busca

* `find(int value)`
* `get(int index)`

Utilizados para localizar ou acessar elementos da lista.

---

### 🔄 Atualização

* `set(int index, int value)`

Responsável por modificar elementos existentes.

---

### 🧩 Métodos Auxiliares

* `isEmpty()`
* `isFull()`
* `count()`
* `display()`

Fornecem suporte ao funcionamento da estrutura e visualização dos dados.

---

## 🧠 Conceito Fundamental: SHIFT (Deslocamento)

Um dos conceitos mais importantes deste projeto é o **deslocamento de elementos no array**, também conhecido como *shift*.

### 🔹 Shift para Direita (Inserção)

Utilizado quando é necessário abrir espaço para um novo elemento.

Exemplo conceitual:

```
[10, 20, 30]
→ inserir no início
→ [_, 10, 20, 30]
```

---

### 🔹 Shift para Esquerda (Remoção)

Utilizado para preencher o espaço deixado por um elemento removido.

```
[10, 20, 30]
→ remover 10
→ [20, 30, _]
```

---

## 🧪 Classe de Teste

O projeto inclui uma classe `Main`, responsável por instanciar e testar a estrutura.

```java
public class Main {
    public static void main(String[] args) {
        MyArrayList lista = new MyArrayList(10);
    }
}
```

Essa classe será utilizada futuramente para validar todas as operações.

---

## 📦 Organização do Projeto

```
📁 array
 ├── MyArrayList.java
 └── Main.java
```

---

## 🧠 Importância do Projeto

Este projeto vai além de uma simples implementação.

Ele representa:

✔ A base das estruturas de dados
✔ O funcionamento interno de coleções
✔ A lógica por trás de operações aparentemente simples

---

## 📈 Próximos Passos

A partir deste esqueleto, será possível evoluir para:

* Implementação completa dos métodos
* Análise de complexidade
* Otimizações
* Estruturas dinâmicas

---

## 🎯 Conclusão

A implementação da `MyArrayList` permite compreender profundamente como listas funcionam internamente.

Mesmo sendo um esqueleto, este projeto estabelece a base necessária para o desenvolvimento de soluções mais complexas e eficientes.

---

## 👨‍💻 Autor

Desenvolvido como atividade acadêmica para a disciplina de Estruturas de Dados.

---

🔥 *Entender isso aqui é um divisor de águas na programação.*
