# 🕵️‍♂️ Cidadão de Olho

Projeto desenvolvido como parte do processo seletivo da Codificar Sistemas Tecnológicos.
O objetivo deste desafio é consumir dados de uma API externa, sincronizá-los localmente e disponibilizar uma interface para visualização das informações.

> 🔗 Projeto original no GitLab:
> https://gitlab.com/patrickpff/cidadao-de-olho

# ⚙️ Tecnologias Utilizadas

- PHP 7.3.10
- Laravel Framework 6.x
- MySQL
- Outras dependências podem ser consultadas no arquivo composer.json

# 🚀 Como executar a aplicação
## 1️⃣ Criar o banco de dados

Crie um banco com o nome:
```
cidadaodeolho
```

## 2️⃣ Preparar o ambiente

No terminal, dentro do diretório do projeto, execute:

php artisan prepare


Esse comando irá configurar a aplicação, rodar migrations e demais preparações necessárias.

## 3️⃣ Iniciar o servidor

Execute:
```
php artisan serve
```

A aplicação estará disponível em:

http://localhost:8000

# 📥 Como sincronizar os dados da API

Na interface da aplicação, clique no botão:

"Clique aqui para sincronizar as informações"

O processo pode levar alguns minutos, pois a API retorna um volume considerável de dados.
Aguarde até a finalização da sincronização.

# 🔍 Funcionalidades

Sincronização de dados externos

Listagem e consulta de informações

Interface simples e objetiva