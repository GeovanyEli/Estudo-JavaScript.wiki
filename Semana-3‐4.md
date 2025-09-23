# 📘 Semana 3-4 – Variáveis e Controle de Fluxo

## 🎯 Metas
- Saber usar operadores de comparação e controle de fluxo.
- Criar condições básicas (if/else) e entender lógica de programação.

---

## 🧮 O que são Operadores?
Operadores são símbolos que realizam operações em valores ou variáveis.

### 🔹 Operadores de Comparação
Usados para comparar dois valores. Retornam `true` ou `false`.

| Operador | Significado              | Exemplo (`x = 5`) | Resultado |
|----------|--------------------------|-------------------|-----------|
| `==`     | Igual (valor)            | `x == "5"`        | `true`    |
| `===`    | Igual (valor e tipo)     | `x === "5"`       | `false`   |
| `!=`     | Diferente (valor)        | `x != 3`          | `true`    |
| `!==`    | Diferente (valor e tipo) | `x !== "5"`       | `true`    |
| `>`      | Maior que                | `x > 3`           | `true`    |
| `<`      | Menor que                | `x < 10`          | `true`    |
| `>=`     | Maior ou igual           | `x >= 5`          | `true`    |
| `<=`     | Menor ou igual           | `x <= 4`          | `false`   |

### 🔹 Operadores Lógicos
Usados para combinar condições.

| Operador | Nome       | Exemplo              | Resultado |
|----------|------------|----------------------|-----------|
| `&&`     | E lógico   | `x > 3 && x < 10`    | `true`    |
| `||`     | OU lógico  | `x < 3 || x > 4`     | `true`    |
| `!`      | Negação    | `!(x > 3)`           | `false`   |

---

## 🔁 Controle de Fluxo com `if`, `else`, `else if`
Permite executar diferentes blocos de código dependendo de condições.

### ✅ Sintaxe Básica
```js
let idade = 20;

if (idade >= 18) {
  console.log("Maior de idade");
} else {
  console.log("Menor de idade");
}
```

### ✅ Com `else if`
```js
let nota = 75;

if (nota >= 90) {
  console.log("Excelente");
} else if (nota >= 70) {
  console.log("Bom");
} else {
  console.log("Precisa melhorar");
}
```

---

## 🛠️ Aplicações no e-CETESB

### 🧪 Exemplo 1: Validação de idade mínima em formulário
```js
let idade = document.getElementById("idade").value;

if (idade >= 18) {
  console.log("Idade válida para prosseguir.");
} else {
  alert("Você precisa ter pelo menos 18 anos para continuar.");
}
```

### 🧪 Exemplo 2: Verificação de campo obrigatório
```js
let nome = document.getElementById("nome").value;

if (nome === "") {
  alert("O campo nome é obrigatório.");
} else {
  console.log("Nome preenchido: " + nome);
}
```

---

## 🧠 Dicas para Debug com "Inspecionar"
- Use o **console** para testar condições rapidamente.
- Inspecione o valor dos campos com `document.getElementById("id").value`.
- Teste diferentes cenários com `if/else` para entender o comportamento do script.

---

## ✅ Atividades Práticas
- [ ] Crie um script que verifica se um número é maior que outro e exibe uma mensagem no console.
- [ ] Simule um formulário que só permite valores acima de 18.
- [ ] Teste operadores lógicos com diferentes combinações de campos.
- [ ] Use o "Inspecionar" para alterar valores e observar o comportamento do script.
