# TÍTUO DA APRESENTAÇÃO

** Introdução ao Git: instalação, conceitos e exemplos práticos **

## O que é Git?


* Git é um **sistema de controle de versão distribuída**
* Ele registra mudanças em arquivos ao longo do tempo.
* Permite voltar para versões anteriores
* Facilita o trabalho em equipe

** Exemplos simples:**

* Sem o Git: 'site_final, 'site_final2', 'site_final_agorasim'
* Com o Git: histório organizado por commits

## Por que usr o Git?

* histórico de alterações
* segurança para testar alterações
* recuperação de versões anteriores
* trabalho colaborativo
* base para o Github, Gitlab e BitBucket

> O Git resolve problemas comuns: perda de arquivos, confusão entre versões e dificuldades para trabalhar em grupo. Ele também é essencial em processos profissionais de desenvolvimento.

## Conceitos Básicos

* ** Repositórios:** pasta controlada pelo Git
* ** Commit:** registro de uma mudança
* ** Branch:** ramificação para desenvolver sem afetar a principal
* ** Merge:** união de mudanças
* ** Remote:** repositório remoto, como no Github

> Esse são os termos mais importantes. Se você entender repositório, commmit, branch e merge, já consegue começar a usar o Git com confiança.

## Fluxo básico do Git 

1. criar ou clonar um repositório
2. alterar arquivos
3. adicionar arquivos ao stage
4. fazer commit
5. enviar para o remoto

## Comandos: 

```bash
git init
git add
git commmit -m "primeira versão"
git push
```

> O fluxo do Git é bem lógico: eu modifico, seleciono o quero salvar, registro aquilo e depois envio ao servidor

## Instalação do Git no Windows

[link para instação no Windows] (https://git-scm.com/install/Windows)

## Instalação no Linux

```bash
sudo apt get install git
```

```bash
sudo dnf install git-all
```

## Verificando a instalação

```bash
git --version
```

## Configuração Inicial

```bash
git config --global user.name "seu nome"
git config ---global user.email "seuemail@exemplo.com"
```

## Opcional:##
```bash
git config --list
```

## Criando o primeiro repositório

```bash
mkdir aula-git
cd aula-git
git init
```

> O comando `git init`transformou uma pasta comum em um repositório Git. A partir dali, o Git começa a acompanhar mudanças 

## Criando o primeiro arquivo   

Criando um arquivo chamado `index.html` ou `texto.txt`

Exemplo:

```html
<h1>Minha primeira aula de Git</h1>
```

## Verificando o Status

**Conteúdo:**

```bash
git status
```

## Adicionando arquivos


```bash
git add index.html
```
ou

```bash
git add .
```
> O `git add`coloca a alteração em uma área intermediária chamada stage. É como dizer: essa mudanças eu quero registrar no próximo commit 


## Fazendo o primeiro commit

```bash
git commit -m "First commit"
```

> O commit é um marco no histórico. A mensagem precisa ser clara, porque depois ela ajuda a entender o que foi feito


## Alterando arquivos e vendo as diferenças

Alterar o arquivo e depois rodar:

```bash
git diff
```

> O `git diff`mostra exatamente o que mudou no arquivo. É muito útil para revisão antes de salvar um novo commit.

## Histório de commits

```bash
git log
```

> O `git log` permite visualizar o histórico do projeto. Cada commit tem identificador, autor, data e mensagem.

## Trabalhando com branch

**Branch** é uma ramificação do projeto.
Ela permite criar uma nova linha de desenvolvimento sem alterar a versão principal.

####Comandos básicos

```bash
git branch nova-funcionalidade
git checkout nova-funcionalidade 
```

ou de forma mais atual:

```bash
git switch -c nova funcionalidade
```

### Criando uma branch para testar uma nova página
Você já tem um site funcionando na branch principal (`main`), mas quer criar uma página "Sobre".


#### Passo a passo

```bash
git switch -c pagina-sobre
```

Agora você cria ou altera o arquivo:

`sobre.html`

No HTML escreva:

```html
<h1>Sobre a empresa</h1>
<p>Esta página apresenta a história da empresa</p>
```

Depois salva:

```bash
git add .
git commit -m "Cria a página sobre"
```

> Percebam que eu não mexi diretamente na versão principal. Criei uma branch separada chamada `página-sobre`. Assim, posso  testar essa nova funcionalidade sem correr o risco de estragar o que já estava funcionando.


## Fazendo merge

**Conteúdo:**
Voltar para o conteúdo principal:

```bash
git switch main
```

Unir a branch

```bash
git merge pagina-sobre
```


> O merge junta o trabalho da branch secundária com a principal. É aqui que  Git mostra sua força na colaboração. 