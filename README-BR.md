# KHOB

## Sobre
Ferramenta desktop para simplificação de mapas de Karnaugh e conversão entre bases numéricas.

Seu nome vem de **K**arnaugh - **H**exadecimal - **O**ctal - **B**inário

## Organização

### View
Estão localizados os arquivos que configuram as interfaces gráficas 

### Controle

Possui um único arquivo main que controla a inicialização do programa, sendo por la a geração do executavel e a execução geral do programa em um editor de código.

### Modelo

Pasta onde se localiza os arquivos de backend, onde configura as funções que são executadas no frontend

### img-e-visuais

Guarda os spryts e arquivos em markdown, arquivos não relacionados com código de programação, mas sim com estética visual e textos longos.

## Sobre o projeto 
  - A aplicação tem como o objetivo auxiliar no desenvolvimento de circuitos digitais, evitando erros
## Funcionalidades
  - possui identificação do karnaugh desejavel e organiza ele de forma correta segundo a saida
  - Ordena a tabela verdade segundo a saida 
  - Oferece calculadora para conversão de bases

## Característica tecnicas

|categoria|Tecnologia|
|-|-|
|Linguagem Back|Python 3.13|
|Linguagem front|Python com CustomTkInter|
|Padrão de organzação|MVC|
|Ambiente de desenvolvimento<br>IDE|VScode<br> VSCodium|
|Controle de versão|Git<br>Github|

## Requisitos

O programa utiliza bibliotecas não nativas do python,sendo necessária a instalação delas para a execução do programa.

|Biblioteca|Instalação|
|:-:|:-:|
|Customtkinter|pip install customtkinter|
|PILL|pip install pillow|

# Clone 

`gh repo clone heithorbevenuto1/Khob`

`git clone https://github.com/heithorbevenuto1/Khob.git`

## Licença 
AGPL-3.0

Este projeto está licenciado sob a **GNU Affero General Public License v3.0 (AGPL-3.0)**.

A AGPL-3.0 é uma licença de código aberto com *copyleft* forte. Isso significa que você é livre para usar, modificar e distribuir este software, desde que **qualquer versão modificada também seja distribuída sob os mesmos termos**.

**⚠️ Importante sobre o uso em rede (SaaS):**
Diferente de outras licenças (como a GPL ou MIT), a AGPL exige que, **se você modificar este software e disponibilizá-lo para interação de usuários através de uma rede (por exemplo, como um serviço web ou uma API)**, você deve tornar o código-fonte da sua versão modificada disponível para esses usuários.

Para ler o texto legal completo e oficial, consulte o arquivo [LICENSE](LICENSE) neste repositório.

