## Guia Prático de JavaScript para Iniciantes

Este guia traz explicações simples e exemplos práticos para você começar a programar em JavaScript.

---

## 1. Variáveis e Tipos de Dados

Use variáveis para **guardar informações** que serão usadas depois.

```js
let nome = "Ana";   // valor pode mudar
const idade = 25;   // constante (não muda)
var cidade = "São Paulo"; // forma antiga, evite

---
## Tipos principais

let texto = "Olá";          // string → guardar textos.
let numero = 10;            // number → cálculos, idades, preços.
let ativo = true;           // boolean → controlar condições ligado/desligado)verdadeiro/falso
let vazio = null;           // nulo
let indefinido;             // undefined (não definido)
let lista = [1, 2, 3];      // array → guardar várias informações em ordem (lista)
let pessoa = {nome: "Ana"}; // objeto → guardar dados organizados em pares chave/valor (estrutura com chaves e valores)

---

## 2. Operadores em JavaScript

### O que é?
Operadores são símbolos usados para realizar **ações** sobre valores e variáveis, como somar, comparar ou verificar condições.

---

### Para que serve?
Servem para:
- Fazer **cálculos matemáticos**.  
- Comparar valores para tomar **decisões**.  
- Combinar condições em estruturas como `if` e `while`.  
- Alterar ou atualizar valores de variáveis.  

---

### Como e quando usar?
Você usa operadores sempre que precisa:
- Fazer contas (`+`, `-`, `*`, `/`).  
- Comparar se algo é igual, maior, menor (`==`, `===`, `>`, `<`).  
- Verificar mais de uma condição ao mesmo tempo (`&&`, `||`).  
- Atribuir novos valores a variáveis (`=`, `+=`).  

---
# Folha de Consulta Rápida: Operadores e Controle de Fluxo

Este material resume os conceitos essenciais de operadores e controle de fluxo em JavaScript.

---

## 1. Operadores Aritméticos

| Operador | Descrição | Exemplo | Resultado |
|----------|-----------|---------|-----------|
| `+`      | Soma      | `5 + 3` | 8 |
| `-`      | Subtração | `5 - 3` | 2 |
| `*`      | Multiplicação | `5 * 3` | 15 |
| `/`      | Divisão   | `10 / 2` | 5 |
| `%`      | Resto da divisão | `10 % 3` | 1 |

**Exemplo prático:**
```js
let total = 10 + 5; // 15
let resto = 10 % 3; // 1

---

Operador | Descrição | Exemplo | Resultado
-- | -- | -- | --
== | Igualdade de valor | 5 == "5" | true
=== | Igualdade de valor e tipo | 5 === "5" | false
!= | Diferente de valor | 5 != 3 | true
!== | Diferente de valor ou tipo | 5 !== "5" | true
> | Maior que | 10 > 5 | true
< | Menor que | 3 < 5 | true
>= | Maior ou igual | 5 >= 5 | true
<= | Menor ou igual | 4 <= 5 | true


