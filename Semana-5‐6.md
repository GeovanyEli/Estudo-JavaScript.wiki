# 📘 Semana 5-6 – Manipulação de Arrays

## 🎯 Metas
- Entender como criar e manipular arrays.
- Aprender métodos básicos de arrays.

---

## 📚 O que é um Array?
Um **array** é uma estrutura que armazena uma lista de valores em uma única variável.

### 🔹 Exemplo de array:
```js
let frutas = ["maçã", "banana", "laranja"];
```
Cada item é acessado por um índice (posição), começando do zero:
```js
console.log(frutas[0]); // "maçã"
```

---

## 🧪 Como Criar Arrays
```js
let numeros = [1, 2, 3, 4];
let nomes = ["Ana", "Carlos", "João"];
let misto = ["texto", 123, true];
```

Você também pode criar um array vazio e adicionar itens depois:
```js
let lista = [];
lista.push("item1");
```

---

## 🛠️ Métodos Básicos de Arrays

### 📏 `.length`
Retorna o número de elementos:
```js
let frutas = ["maçã", "banana"];
console.log(frutas.length); // 2
```

### 🔍 `.indexOf()`
Retorna o índice de um item (ou -1 se não existir):
```js
console.log(frutas.indexOf("banana")); // 1
```

### ✅ `.includes()`
Verifica se um item existe:
```js
console.log(frutas.includes("maçã")); // true
```

### ➕ `.push()` e `.pop()`
Adiciona ou remove do final:
```js
frutas.push("uva"); // adiciona
frutas.pop();        // remove
```

### ➖ `.shift()` e `.unshift()`
Remove ou adiciona no início:
```js
frutas.shift();      // remove primeiro
frutas.unshift("kiwi"); // adiciona no início
```

---

## 🧠 Aplicações no e-CETESB
Arrays podem representar listas de campos, opções de formulários ou dados recebidos de APIs.

### 🧪 Exemplo: Verificar se um campo está na lista de obrigatórios
```js
let obrigatorios = ["nome", "email", "cpf"];
let campo = "email";

if (obrigatorios.includes(campo)) {
  console.log("Campo obrigatório encontrado: " + campo);
} else {
  console.log("Campo não obrigatório.");
}
```

### 🧪 Exemplo: Validar múltiplos campos preenchidos
```js
let preenchidos = ["nome", "cpf"];
let obrigatorios = ["nome", "email", "cpf"];

obrigatorios.forEach(campo => {
  if (!preenchidos.includes(campo)) {
    console.log("Falta preencher: " + campo);
  }
});
```

---

## 🧪 Atividades Práticas
- [ ] Crie uma lista com nomes e verifique se um nome específico está presente.
- [ ] Adicione e remova itens de um array.
- [ ] Simule uma lista de campos obrigatórios e verifique se todos foram preenchidos.
- [ ] Use `.forEach()` para percorrer os campos e imprimir mensagens no console.

---

## 🧠 Dicas
- Arrays são muito usados para validar formulários.
- Combine arrays com `if` e `forEach` para criar lógicas poderosas.
- Use o console para testar cada método e entender seu funcionamento.
