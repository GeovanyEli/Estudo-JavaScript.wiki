# 📘 Semana 9-10 – Manipulação de Strings

## 🎯 Metas
- Aprender a manipular textos com métodos úteis do JavaScript.
- Aplicar validações e transformações em campos de formulários.
- Utilizar strings para mensagens, alertas e lógica no sistema e-CETESB.

---

## 📚 O que é uma String?
Uma **string** é uma sequência de caracteres usada para representar textos.

```js
let mensagem = "Olá, Geovany!";
```

Strings são usadas em:
- Mensagens de alerta
- Validações de campos
- Comunicação com o usuário
- Dados recebidos de formulários

---

## 🛠️ Métodos de Manipulação de Strings

### 🔠 `.toUpperCase()`
Transforma todos os caracteres em maiúsculas:
```js
let nome = "geovany";
console.log(nome.toUpperCase()); // "GEOVANY"
```

### 🔡 `.toLowerCase()`
Transforma todos os caracteres em minúsculas:
```js
let nome = "GEOVANY";
console.log(nome.toLowerCase()); // "geovany"
```

### 🧹 `.trim()`
Remove espaços extras no início e fim:
```js
let campo = "   texto   ";
console.log(campo.trim()); // "texto"
```

### 🔄 `.replace()`
Substitui partes da string:
```js
let frase = "Olá usuário";
console.log(frase.replace("usuário", "Geovany")); // "Olá Geovany"
```

### ✂️ `.split()`
Divide a string em partes (gera um array):
```js
let frase = "nome,email,cpf";
let campos = frase.split(",");
console.log(campos); // ["nome", "email", "cpf"]
```

### 🔗 `.join()`
Une os elementos de um array em uma string:
```js
let campos = ["nome", "email", "cpf"];
let frase = campos.join(", ");
console.log(frase); // "nome, email, cpf"
```

### 🔢 `.length`
Retorna o número de caracteres:
```js
let texto = "CETESB";
console.log(texto.length); // 6
```

---

## 🧪 Aplicações no e-CETESB

### ✅ Exemplo: Validação de campo vazio com `.trim()`
```js
let nome = document.getElementById("nome").value;

if (nome.trim() === "") {
  alert("O campo nome é obrigatório.");
}
```

### ✅ Exemplo: Normalizar texto para comparação
```js
let entrada = "SIM";

if (entrada.toLowerCase() === "sim") {
  console.log("Resposta afirmativa detectada.");
}
```

### ✅ Exemplo: Gerar mensagem com campos faltando
```js
let faltando = ["email", "cpf"];
let mensagem = "Faltam os campos: " + faltando.join(", ");
alert(mensagem);
```

---

## ✅ Atividades Práticas
- [ ] Transforme uma frase em letras maiúsculas e minúsculas.
- [ ] Remova espaços extras de um campo de texto.
- [ ] Substitua uma palavra em uma frase por outra.
- [ ] Divida uma string com campos separados por vírgula e liste-os.
- [ ] Una os campos de um array em uma frase para exibir em alerta.

---

## 💡 Dicas
- Use `.trim()` sempre que for validar campos de texto.
- Combine `.toLowerCase()` com `if` para aceitar variações de resposta.
- Use `.split()` para transformar textos em listas e `.join()` para exibir mensagens.
- Teste cada método no console para entender seu funcionamento.
