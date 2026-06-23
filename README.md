# Como subir um projeto já pronto para o GitHub

Este guia mostra o passo a passo para enviar um projeto já desenvolvido para um repositório no GitHub.

## 1. Criar um repositório no GitHub

1. Acesse o GitHub.
2. Clique em **New Repository**.
3. Escolha um nome para o repositório.
4. Clique em **Create Repository**.

---

## 2. Clonar o repositório

Abra o **PowerShell**, **CMD** ou o terminal do **VS Code** e navegue até a pasta onde deseja salvar o projeto.

Exemplo (Área de Trabalho):

```bash
cd Desktop
```

Clone o repositório:

```bash
git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
```

Exemplo:

```bash
git clone https://github.com/AnacarolinaDVieiraa/ds-pam2-projeto-tcc-neuroband.git
```

---

## 3. Copiar os arquivos do projeto

Abra a pasta criada pelo comando `git clone` e copie para dentro dela todos os arquivos do seu projeto.

**Não copie as seguintes pastas:**

* `.git`
* `node_modules`

> Caso o projeto utilize Node.js, a pasta `node_modules` poderá ser recriada posteriormente executando:

```bash
npm install
```

---

## 4. Abrir o terminal na pasta do projeto

Abra o terminal dentro da pasta do repositório clonado.

Exemplo:

```bash
cd ds-pam2-projeto-tcc-neuroband
```

---

## 5. Adicionar os arquivos ao Git

```bash
git add .
```

---

## 6. Verificar o status

```bash
git status
```

Os arquivos deverão aparecer em verde, indicando que estão prontos para serem enviados.

---

## 7. Criar um commit

```bash
git commit -m "Initial commit"
```

---

## 8. Enviar o projeto para o GitHub

```bash
git push
```

---

## 9. Conferir o repositório

Atualize a página do repositório no GitHub. Se tudo ocorreu corretamente, todos os arquivos do projeto estarão disponíveis.

---

# Resumo dos comandos

```bash
cd Desktop

git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git

cd NOME_DO_REPOSITORIO

git add .

git status

git commit -m "Initial commit"

git push
```

---

## Observações

* Crie o repositório no GitHub antes de iniciar o processo.
* Sempre copie os arquivos do projeto para dentro da pasta clonada pelo Git.
* Nunca envie a pasta `node_modules`, pois ela pode ser recriada com `npm install`.
* Não copie a pasta oculta `.git`, pois ela contém o histórico do repositório.
* Utilize mensagens de commit descritivas para facilitar o controle de versões do projeto.
