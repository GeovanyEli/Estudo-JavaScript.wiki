
# 📘 Semana 7-8 – Estruturas de Repetição e Funções

## 🎯 Metas
- Aprender a usar laços de repetição para percorrer dados.
- Criar funções simples e reutilizáveis.
- Aplicar lógica prática em formulários e dados do sistema e-CETESB.

---

## 🔁 Estruturas de Repetição
Permitem executar um bloco de código várias vezes.

### 🔹 `for`
Usado quando sabemos o número de repetições.
```js
for (let i = 0; i < 5; i++) {
  console.log("Repetição número: " + i);
}
```

### 🔹 `while`
Usado quando a condição depende de algo externo.
```js
let i = 0;
while (i < 5) {
  console.log("Contador: " + i);
  i++;
}
```

### 🔹 `forEach()`
Usado para percorrer arrays.
```js
let campos = ["nome", "email", "cpf"];
campos.forEach(function(campo) {
  console.log("Campo: " + campo);
});
```

---

## 🧠 Funções em JavaScript
Funções são blocos de código que executam uma tarefa e podem ser reutilizados.

### 🔹 Função Declarativa
```js
function saudacao(nome) {
  return "Olá, " + nome;
}
console.log(saudacao("Geovany"));
```

### 🔹 Função com Parâmetros
```js
function soma(a, b) {
  return a + b;
}
console.log(soma(5, 3)); // 8
```

### 🔹 Arrow Function (Função de seta)
```js
const saudacao = (nome) => {
  return `Olá, ${nome}`;
};
console.log(saudacao("Geovany"));
```

---

## 🛠️ Aplicações no e-CETESB

### ✅ Exemplo: Validar campos obrigatórios com `forEach`
```js
let obrigatorios = ["nome", "email", "cpf"];
let preenchidos = ["nome", "cpf"];

obrigatorios.forEach(campo => {
  if (!preenchidos.includes(campo)) {
    console.log("Falta preencher: " + campo);
  }
});
```

### ✅ Exemplo: Função para validar idade
```js
function validarIdade(idade) {
  if (idade >= 18) {
    return "Idade válida";
  } else {
    return "Idade inválida";
  }
}
console.log(validarIdade(20));
```

### ✅ Exemplo: Função para somar valores de campos
```js
function somarCampos(valor1, valor2) {
  return valor1 + valor2;
}
let total = somarCampos(100, 250);
console.log("Total: R$ " + total);
```

---

## 🧪 Atividades Práticas
- [ ] Crie uma função que receba dois números e retorne a soma.
- [ ] Use `for` para imprimir os números de 1 a 10.
- [ ] Use `forEach` para listar os campos obrigatórios de um formulário.
- [ ] Crie uma função que valide se um campo está vazio e retorne uma mensagem.

---

## 🧠 Dicas
- Use funções para organizar seu código e evitar repetição.
- Use `forEach` para validar listas de campos em formulários.
- Teste suas funções no console para entender o comportamento.
