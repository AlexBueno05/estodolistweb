
# EsToDoList

> O EsToDoList é um projeto escolar criado com a ideia de resolver as dores dos estudantes com a organização de tarefas. Atualmente ele trás a possibilidade de utilizalo para tarefas fora da escola, com a separação de categorias.


**Autor(a):** Alex Bueno Camargo\
**Turma:** Técnico em Desenvolvimento de Sistemas, 2026/2\
**Unidades curriculares:** Projetos de Software I - Programação Back-end - Banco de Dados\
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima\
**Escola:** SENAI/SESI Itapeva

\---

## Sobre o projeto

O Sistema tem como objetivo resolver os problemas dos estudantes com a organização das suas tarefas, ele reune tudo em um só lugar para que o usuário não se esqueça de prazos e não perca atividades. Em nosso software, temos a possibilidade de adicionar tarefas (com a possibilidade de adicionar Nome da tarefa, Descrição, Categoria, Prazo e Prioridade), editar tarefas (podendo mudar todas as informações com excessão do status), concluir/reabrir tarefa (muda o status de "Pendente" para "Concluída" e vice e versa) e excluir tarefa (apaga a tarefa do banco de dados). Temos a possibilidade de fazer cadastro utilizando o e-mail e senha

## Funcionalidades

* \[x] Entrar no sistema com login e sair (logout)
* \[x] Proteger as páginas: sem login, o sistema manda para a tela de entrada
* \[x] Cadastrar tarefa, com nome, descrição, categoria, prazo e prioridade
* \[x] Listar as tarefas, com a prioridade e o status de cada uma
* \[x] Validar o formulário (campos obrigatórios e prazo válido)
* \[x] Concluir tarefa
* \[x] Editar tarefa
* \[x] Excluir tarefa, com tela de confirmação
* \[x] Reabrir tarefa concluída (desafio da Aula 19)
* \[x] Publicar o sistema na internet (deploy)

## Telas

|Login|Lista de tarefas|
|-|-|
[Tela de login](docs/prints/tela-login.png)| [Lista de tarefas](docs/prints/lista-tarefas.png)|

|Nova tarefa|Tarefa concluída e botão Reabrir|
|-|-|
|[Formulário de nova tarefa](docs/prints/tela-formulario.png)|[Tarefa concluída com o botão Reabrir](docs/prints/reabrir.png)|

## Tecnologias usadas

|Parte|Tecnologia|
|-|-|
|Linguagem|Python 3|
|Framework web|Flask|
|Páginas (templates)|HTML com Jinja|
|Estilo|Tailwind CSS (pela CDN) e um `style.css`|
|Banco de dados|MySQL|
|Conexão com o banco|mysql-connector-python|
|Controle de versão|Git e GitHub|

## Como rodar no seu computador

### O que você precisa ter instalado

* Python 3 (confira com `python --version`)
* MySQL Server e MySQL Workbench
* Git

### Passo a passo

**1. Baixe o projeto**

```
git clone https://github.com/\AlexBueno05/\estodolistweb.git
cd \estodolistweb
```

**2. Instale as bibliotecas**

```
pip install flask mysql-connector-python
```

**3. Crie o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e clique no raio para executar.

> \*\*Atenção:\*\* esse script apaga o banco `estodolist` e todas as tarefas cadastradas toda vez que é executado.

**4. Confira a conexão com o banco**

No arquivo `database.py`, na função `conectar`, confira se `host`, `user`, `password` e `database` são os do **seu** MySQL.

**5. Ligue o sistema**

```
python app.py
```

**6. Abra no navegador**

Acesse `http://localhost:5000`. O login de teste está definido no início do `app.py` (`ADMIN\_EMAIL` e `ADMIN\_SENHA`).

## Estrutura do projeto

```
EsToDoList/
├── app.py                 # Rotas do site (o "cérebro")
├── database.py            # Funções que conversam com o banco (SQL)
├── scriptbd.sql           # Cria o banco e a tabela
├── public/
│   ├── img/
│   │   └── erro404.jpg    
│   └── style.css          # Estilos próprios
├── templates/
│   ├── base.html          # Molde de todas as páginas
│   ├── _mensagens.html    # Mensagens (flash) de aviso
│   ├── index.html         # Lista de tarefas
│   ├── formulario.html    # Cadastrar e editar tarefa
│   ├── confirmar\_exclusao.html
│   └── login.html
├── docs/
│   └── prints
│       ├── lista-tarefas.png
│       ├── reabrir.png
│       ├── tela-formulario.png
│       ├── tela-login
└── README.md
```

## Rotas do sistema

|Rota|Método|O que faz|
|-|-|-|
|`/`|GET|Mostra a lista de tarefas|
|`/login`|GET e POST|Mostra o formulário e confere e-mail e senha|
|`/logout`|GET|Encerra o acesso e volta para o login|
|`/adicionar`|GET e POST|Mostra o formulário e cadastra a tarefa|
|`/editar/<id>`|GET e POST|Mostra o formulário preenchido e salva a alteração|
|`/concluir/<id>`|POST|Muda o status da tarefa para Concluída|
|`/reabrir/<id>`|POST|Volta a tarefa concluída para Pendente|
|`/excluir/<id>`|GET e POST|Pede a confirmação e apaga a tarefa|

## Banco de dados

Tabela `tarefa`:

|Coluna|Tipo|Observação|
|-|-|-|
|`idTarefa`|INT|Chave primária, numerada sozinha pelo MySQL|
|`nomeTarefa`|VARCHAR(30)|Obrigatório|
|`descricao`|VARCHAR(100)|Opcional|
|`categoria`|VARCHAR(30)|Obrigatório|
|`dataPrazo`|DATE|Obrigatório|
|`prioridade`|ENUM|`ALTA`, `MEDIA` ou `BAIXA`|
|`status`|ENUM|`Pendente`, `Concluída` ou `Não realizada` (padrão: Pendente)|

## Desafio da Aula 19: reabrir tarefa

**O problema:** Antes de adicionar o botão reabrir, quando concluiamos uma tarefa, era impossível fazer com que ela voltasse a ser pendente. Quando marcavamos a tarefa como concluída sem querer, era necessário apagá-la e adicionar outra igual. Com o botão reabrir, com um click você pode mudar o status da tarefa para pendente novamente.

**Como resolvi:**

* Em `database.py`: A função reabrir muda o status da tarefa de "Concluída" para "Pendente", através do comando `UPDATE tarefa SET status = 'Pendente' WHERE idTarefa = %s`
* Em `app.py`: A rota confere se a tarefa existe ou se o seu status está como "Pendente". Ela só aceita POST pois ela tem a função somente de alterar o status da tarefa. 
* Em `index.html`: Utilizando um `if` do Jinja, podemos fazer com que o botão só apareça quando `tarefa.status == "Concluída"`

**O que aprendi / maior dificuldade:** Minha maior dificuldade foi entender como faria para que o botão só aparecesse quando a tarefa estivesse concluida, isso me fez aprender mais sobre como usar o Jinja para criar elementos que só aparecem quando um determinado evento ocorre.

## Limitações conhecidas

* Existe um único usuário de teste; não há cadastro de usuários.
* Temos que rolar toda a lista para encontrar uma tarefa.
* Tarefas concluídas, pendentes e de todas categorias estão juntas.

## Próximos passos

* \[x] Publicar o sistema na internet (deploy) https://estodolistweb-sigma.vercel.app/
* \[x] Mover os segredos do código para variáveis de ambiente
* \[ ] Filtrar por categoria
* \[ ] Buscar por nome

## Autor(a)

**Alex Bueno camargo**

* GitHub: [https://github.com/AlexBueno05](https://github.com/AlexBueno05)
* E-mail: alex.bueno.senai@gmail.com

<!-- Projeto desenvolvido para fins de estudo na disciplina de Projetos de Software I. -->