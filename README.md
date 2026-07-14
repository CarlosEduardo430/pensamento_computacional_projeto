## 🏗️ Panorama Geral do README.md

O documento foi projetado para destacar o teu projeto de **Açaiteria** utilizando a biblioteca gráfica `Tkinter`. Ele contém:

1. **Título Atractivo:** Alinhado com o tema do projeto.
2. **Descrição do Projeto:** O que o sistema faz de forma clara.
3. **Funcionalidades:** Explicação visual do fluxo do programa.
4. **Instruções de Implementação/Execução:** Como o professor ou colegas podem rodar o código na máquina deles.
5. **Destaque de Conceitos de Programação:** Explicação didática de como as listas, dicionários e a interface gráfica trabalham juntos.

# 🍧 Sistema de Vendas e Gerenciamento - Açaiteria

Bem-vindo ao repositório do **Sistema de Gerenciamento de Açaiteria**! Este projeto foi desenvolvido em **Python** utilizando a biblioteca gráfica **Tkinter** para fornecer uma interface de utilizador (UI) amigável, intuitiva e funcional para o controle de stock e vendas de uma açaiteria.

---

## 🚀 Funcionalidades Principais

O sistema foi desenhado para simular o dia a dia de um negócio real, contando com as seguintes ferramentas:

1. **Gestão de Stock (CRUD Básico):**
   * **Cadastro:** Adicione novos produtos informando nome, quantidade em stock, preço, validade e descrição.
   * **Exclusão:** Remova produtos do sistema com uma caixa de diálogo de confirmação de segurança.
   * **Visualização de Detalhes:** Selecione qualquer item da lista e veja todas as informações detalhadas em um pop-up.
2. **Visualização Dinâmica:** Listagem automática dos produtos com barra de rolagem inteligente (`Scrollbar`).
3. **Módulo de Vendas Realista:**
   * Busca e abate automático do stock ao realizar uma venda.
   * Cálculo do valor total em tempo real com base na quantidade vendida.
   * Validação para impedir vendas caso o stock seja insuficiente.
4. **Validação de Erros Segura:** Tratamento de dados para garantir que preços e quantidades sejam números válidos (prevenindo quebras no programa com `try/except`).

---

## 🛠️ Tecnologias e Estruturas Utilizadas

* **Python 3**: Linguagem base do projeto.
* **Tkinter**: Biblioteca padrão do Python para criação de interfaces gráficas (GUI).
* **Estruturas de Dados Dinâmicas**:
  * **Listas (`[]`)**: Para armazenar e ordenar a coleção de produtos ativos.
  * **Dicionários (`{}`)**: Para mapear as propriedades de cada produto individualmente (nome, preço, stock, etc.).
* **Tratamento de Exceções (`try/except`)**: Utilizado na conversão de entradas de texto para números, garantindo estabilidade ao sistema.

---

## 💻 Como Executar o Projeto

Para rodar este sistema na tua máquina, só precisas de ter o Python instalado. Não é necessária a instalação de nenhuma dependência externa!

1. **Clona este repositório** ou descarrega o código fonte.
2. **Abre o terminal** na pasta onde o arquivo está guardado.
3. **Executa o comando**:
   ```bash
   python nome_do_teu_arquivo.py

```

*(Substitui `nome_do_teu_arquivo.py` pelo nome real do arquivo guardado na tua máquina).*

---

## 📚 Método Educativo: O que aprendemos aqui?

Este projeto demonstra a aplicação prática de vários conceitos fundamentais de desenvolvimento de software:

### 🧩 Interface Gráfica (GUI) vs Interface de Linha de Comando (CLI)

Diferente dos exemplos iniciais que rodam apenas no terminal escuro, a utilização do `Tkinter` introduz o conceito de **Programação Orientada a Eventos**, onde o código aguarda ações do utilizador (como cliques em botões) para executar funções específicas.

### 🔄 Manipulação de Dados em Memória

Os produtos adicionados são geridos em tempo de execução usando uma estrutura composta (uma lista contendo vários dicionários):

```python
# Exemplo da estrutura utilizada:
produtos = [
    {
        "nome": "açaí comum",
        "estoque": 100,
        "preco": 8.90,
        "validade": "10/12/2026",
        "descricao": "Sabor clássico."
    }
]

```

### 🛡️ Validação de Inputs (Clean Code)

O programa limpa espaços em branco acidentais usando o método `.strip()`, substitui vírgulas por pontos flutuantes (`.replace(",", ".")`) para evitar erros de digitação do utilizador no preço, e impede valores negativos em campos lógicos.

---

## 👥 Participantes e Organização

* **Projeto Desenvolvido por:** [Insere o teu Nome / Nomes do Grupo aqui]
* **Disciplina:** Pensamento Computacional - Projeto Código da Transformação

```

---

## ⚙️ Instruções de Implementação

1. **Cria um arquivo** chamado `README.md` na raiz do teu projeto local.
2. **Copia e cola** o texto acima dentro desse arquivo.
3. Altera a última linha (`[Insere o teu Nome / Nomes do Grupo aqui]`) com o teu nome e o dos teus parceiros de grupo.
4. Faz o `commit` e o `push` para o teu repositório do GitHub antes da apresentação. Isso fará com que a página inicial do teu repositório fique muito profissional e organizada para o teu professor!
