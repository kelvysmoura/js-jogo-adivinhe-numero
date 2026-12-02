# Boletim do Aluno

### Lógica de Programação com JavaScript: funções e arrays

### Construa um programa que calcula a média e a situação de um aluno em 11 etapas. Na primeira parte você pratica **funções**. Na segunda parte você aprende **arrays**.

> **Regra:** só avance quando todo o resultado esperado da etapa estiver funcionando.

---

## Sumário

- [Como começar](#como-começar)
- [Como entregar](#como-entregar)
- **Parte 1: Funções**
  - [Etapa 1: Boas-vindas](#etapa-1-boas-vindas)
  - [Etapa 2: Nome do aluno](#etapa-2-nome-do-aluno)
  - [Etapa 3: Pedir uma nota](#etapa-3-pedir-uma-nota)
  - [Etapa 4: Validar a nota](#etapa-4-validar-a-nota)
  - [Etapa 5: Calcular a média](#etapa-5-calcular-a-média)
  - [Etapa 6: Situação do aluno](#etapa-6-situação-do-aluno)
- [Pausa para pensar](#pausa-para-pensar)
- **Parte 2: Arrays**
  - [Etapa 7: O primeiro array](#etapa-7-o-primeiro-array)
  - [Etapa 8: Guardar as notas](#etapa-8-guardar-as-notas)
  - [Etapa 9: Mostrar as notas](#etapa-9-mostrar-as-notas)
  - [Etapa 10: Média com array](#etapa-10-média-com-array)
  - [Etapa 11: Maior e menor nota](#etapa-11-maior-e-menor-nota)
- [Desafios extras](#desafios-extras)
- [Referência rápida](#referência-rápida)
- [Erros comuns](#erros-comuns)
- [Documentação MDN](#documentação-mdn)

---

## Como começar

1. Faça um **fork** deste repositório e **clone** o seu fork para o seu computador.
2. Abra a pasta no VS Code.
3. Crie o arquivo **`index.html`** com a estrutura básica de uma página HTML.
4. Crie o arquivo **`script.js`** e carregue ele no `index.html` com a tag `<script>`, **logo antes de `</body>`**.
5. Abra o `index.html` no navegador (ou use a extensão **Live Server**).
6. A cada alteração: **salve** (Ctrl+S) e **recarregue** a página (F5).

> Deixe o **console** aberto (F12 → aba *Console*) para ver erros e usar `console.log()`.

---

## Como entregar

Faça **um commit por etapa concluída**:

```bash
git add .
git commit -m "etapa 1: funcao de boas-vindas"
git push
```

---

# Parte 1: Funções

> Nesta parte, **todo** o código fica dentro de funções. Fora delas, só ficam as **chamadas**.

## Etapa 1: Boas-vindas

**Tarefa:** crie a função `mostrarBoasVindas()`. Ela mostra, com `alert()`, uma mensagem de boas-vindas e depois uma mensagem explicando o que o programa faz. Depois, **chame** a função.

**Resultado esperado:**

- Ao abrir a página, aparecem as duas mensagens
- Se você apagar a linha da **chamada**, nada aparece (a função existe, mas ninguém mandou ela rodar)
- Se você chamar a função duas vezes, as mensagens aparecem duas vezes

---

## Etapa 2: Nome do aluno

**Tarefa:** crie duas funções:

- `pedirNome()`: pede o nome com `prompt()` e **devolve** (`return`) o nome digitado
- `mostrarSaudacao(nome)`: recebe o nome como **parâmetro** e mostra *"Olá, Maria!"* usando template string

Guarde o resultado de `pedirNome()` em uma variável e passe essa variável para `mostrarSaudacao()`.

**Resultado esperado:**

- O programa pede o nome e mostra *"Olá, Maria!"* com o nome digitado
- `pedirNome()` **não** usa `alert()`: quem mostra a mensagem é `mostrarSaudacao()`

---

## Etapa 3: Pedir uma nota

**Tarefa:** crie a função `pedirNota(numero)`. Ela pede uma nota com a mensagem *"Digite a nota 1"* (usando o parâmetro `numero`) e devolve a nota **convertida para número**.

Chame a função três vezes e guarde as notas em `nota1`, `nota2` e `nota3`. Mostre as três no console.

**Resultado esperado:**

- O programa pede *"Digite a nota 1"*, *"Digite a nota 2"* e *"Digite a nota 3"*
- No console, `typeof nota1` mostra `"number"`

---

## Etapa 4: Validar a nota

**Tarefa:** crie a função `ehNotaValida(texto)`. Ela recebe o texto digitado no `prompt()` e devolve `true` se for uma nota de 0 a 10, ou `false` caso contrário.

Depois, use `ehNotaValida()` dentro de `pedirNota()` com um `while`: enquanto a nota for inválida, mostre o aviso e peça de novo.

> **Dica:** cuidado! `Number("")` e `Number(null)` viram `0`. Verifique se o texto está vazio (`""`) ou se o usuário cancelou (`null`) **antes** de converter.

**Resultado esperado:**

- Digitando `abc`, `-1`, `11`, nada ou clicando em **Cancelar**, aparece *"Nota inválida! Digite de 0 a 10."* e a mesma nota é pedida de novo
- Notas como `0`, `7`, `8.5` e `10` são aceitas

---

## Etapa 5: Calcular a média

**Tarefa:** crie a função `calcularMedia(n1, n2, n3)`, que **devolve** a média das três notas. Mostre a média com `alert()`.

**Resultado esperado:**

- Com as notas `7`, `8` e `9`, aparece *"Média: 8"*
- Com as notas `10`, `5` e `6`, aparece *"Média: 7"*
- `calcularMedia()` **não** usa `alert()`: ela só calcula e devolve

---

## Etapa 6: Situação do aluno

**Tarefa:** crie a função `verificarSituacao(media)`. Ela devolve:

- `"Aprovado"` se a média for 7 ou mais
- `"Recuperação"` se a média for 5 ou mais (e menor que 7)
- `"Reprovado"` se a média for menor que 5

Mostre o resultado final em uma única mensagem.

**Resultado esperado:**

- Aparece *"Maria, sua média foi 8. Situação: Aprovado"*
- Média `6` mostra *"Recuperação"* e média `4` mostra *"Reprovado"*

---

## Pausa para pensar

O boletim funciona... para **3 notas**. Agora tente responder:

- E se o aluno tiver **4 notas**? Quantas linhas do código você precisa mudar?
- E se tiver **10 notas**? Você criaria `nota1`, `nota2`, ..., `nota10`?
- E se **cada aluno** tiver uma quantidade diferente de notas?

> Faça o teste: tente mudar o programa para 4 notas e conte quantos lugares precisou mexer. Precisamos de um jeito de guardar **vários valores em uma única variável**. É para isso que servem os **arrays**.

---

# Parte 2: Arrays

## Etapa 7: O primeiro array

**Tarefa:** em um arquivo separado (ou no console do navegador), crie o array `const notas = [7, 8.5, 6];` e use `console.log()` para descobrir:

- a primeira nota (`notas[0]`)
- a terceira nota
- quantas notas existem (`notas.length`)
- a última nota, **sem** escrever o número da posição (use `notas.length`)
- o que aparece em `notas[3]`

**Resultado esperado:**

- Você sabe explicar por que a primeira nota está na posição `0`
- Você sabe explicar por que `notas[3]` mostra `undefined`
- Adicionando uma nota com `notas.push(10)`, o `length` passa a ser `4`

---

## Etapa 8: Guardar as notas

**Tarefa:** pergunte quantas notas o aluno tem. Crie a função `pedirNotas(quantidade)`, que:

1. cria um array vazio
2. usa um `while` para chamar `pedirNota()` a quantidade de vezes pedida
3. coloca cada nota no array com `push()`
4. **devolve** o array

Mostre o array no console.

**Resultado esperado:**

- Digitando `4`, o programa pede *"Digite a nota 1"* até *"Digite a nota 4"*
- No console aparece o array com as 4 notas, por exemplo `[7, 8, 9, 6]`
- A validação da Etapa 4 continua funcionando (sua função `pedirNota()` foi **reaproveitada**)

---

## Etapa 9: Mostrar as notas

**Tarefa:** crie a função `mostrarNotas(notas)`, que recebe o array e usa um `while` para montar um texto com todas as notas. Mostre tudo em **um único** `alert()`.

> **Dica:** `"\n"` dentro de um texto faz uma quebra de linha.

**Resultado esperado:**

- Aparece uma única mensagem assim:

  ```
  Nota 1: 7
  Nota 2: 8
  Nota 3: 9
  Nota 4: 6
  ```

- Funciona com qualquer quantidade de notas

---

## Etapa 10: Média com array

**Tarefa:** reescreva `calcularMedia()` para receber o **array** de notas: `calcularMedia(notas)`. Use um `while` para somar todas as notas e divida pelo tamanho do array.

**Resultado esperado:**

- Com `[7, 8, 9]`, a média é `8`
- Com `[10, 5]`, a média é `7.5`
- Com `[7, 8, 9, 6]`, a média é `7.5`
- A função `verificarSituacao()` continua funcionando **sem nenhuma mudança**

---

## Etapa 11: Maior e menor nota

**Tarefa:** crie as funções `maiorNota(notas)` e `menorNota(notas)`. Mostre as duas no final do programa.

> **Dica:** comece guardando a primeira nota (`notas[0]`) como "maior até agora" e compare com as outras.

**Resultado esperado:**

- Com `[7, 8, 9, 6]`, aparece *"Maior nota: 9"* e *"Menor nota: 6"*
- Funciona mesmo se a maior ou a menor nota for a primeira do array

---

## Desafios extras

### Desafio A: Laço `for`

**Tarefa:** reescreva os `while` que percorrem o array usando `for`.

**Resultado esperado:**

- O programa continua funcionando igual
- Você sabe explicar onde ficam, no `for`, as três partes que estavam espalhadas no `while` (início, condição e incremento)

### Desafio B: Notas abaixo da média

**Tarefa:** crie a função `contarAbaixoDe(notas, limite)`, que devolve quantas notas estão abaixo do limite.

**Resultado esperado:**

- Com `[7, 4, 9, 5]` e limite `7`, aparece *"2 notas abaixo de 7"*

### Desafio C: Descartar a pior nota

**Tarefa:** calcule também a média **sem a menor nota**, reaproveitando as funções que você já criou.

**Resultado esperado:**

- Com `[7, 4, 9, 8]`, aparece *"Média sem a pior nota: 8"*

### Desafio D: Turma inteira

**Tarefa:** depois de cada aluno, pergunte com `confirm()` se quer cadastrar outro. Guarde os nomes em um array e as médias em outro.

**Resultado esperado:**

- No fim, aparece a lista de todos os alunos com as médias
- Aparece também a média da turma (use `calcularMedia()` no array de médias)

---

## Referência rápida

### Funções

```js
function nomeDaFuncao(parametro1, parametro2) {
    // corpo da função
    return resultado; // devolve um valor para quem chamou
}

const valor = nomeDaFuncao(argumento1, argumento2); // chamada
```

| Conceito | O que é |
| --- | --- |
| Definição | Criar a função com `function`. Ela **não** roda sozinha |
| Chamada | `nomeDaFuncao()`. É aqui que a função roda |
| Parâmetro | Variável da função que recebe um valor na chamada |
| `return` | Devolve um valor para quem chamou e **encerra** a função |

### Arrays

| Código | O que faz | Exemplo com `notas = [7, 8, 9]` |
| --- | --- | --- |
| `[]` | Cria um array vazio | `const lista = []` |
| `notas[i]` | Pega o item na posição `i` (começa em `0`) | `notas[0]` → `7` |
| `notas.length` | Quantidade de itens | `3` |
| `notas[notas.length - 1]` | Último item | `9` |
| [`notas.push(x)`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/push) | Adiciona `x` no final | `[7, 8, 9, x]` |
| [`notas.pop()`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) | Remove e devolve o último item | devolve `9` |
| [`notas.includes(x)`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/includes) | Verifica se `x` está no array | `notas.includes(8)` → `true` |

### Percorrer um array

```js
let i = 0;
while (i < notas.length) {
    console.log(notas[i]);
    i++;
}
```

### Outros

| Código | O que faz |
| --- | --- |
| `"\n"` | Quebra de linha dentro de um texto |
| [`media.toFixed(1)`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) | Mostra o número com 1 casa decimal (`8.333...` → `"8.3"`) |

---

## Erros comuns

| Problema | Provável causa |
| --- | --- |
| A função existe, mas nada acontece | Você definiu a função, mas não **chamou** |
| Aparece `undefined` no lugar do resultado | Faltou o `return` na função |
| A variável fica `undefined` dentro da função | Faltou passar o **argumento** na chamada |
| Campo vazio é aceito como nota `0` | `Number("")` é `0`. Verifique o texto antes de converter |
| A média dá `NaN` | O laço foi até `i <= notas.length`. A última posição é `length - 1`, então use `<` |
| A média está errada (só a última nota) | A variável `soma` foi criada **dentro** do laço. Crie antes do `while` |
| Pegou a nota errada | A primeira posição é `0`, não `1` |
| `push` funciona com `const`? | Sim! `const` impede trocar o array inteiro, mas deixa mudar o que tem dentro |
| A página travou | Loop infinito: esqueceu o `i++` no `while` |

---

## Documentação MDN

- [Funções](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Functions)
- [`return`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/return)
- [Arrays](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [`while`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/while) e [`for`](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/for)
- [Template strings](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Template_literals)
