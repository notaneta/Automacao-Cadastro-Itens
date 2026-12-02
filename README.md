# Automação de Cadastro de Itens

Projeto em Python que automatiza o cadastro de produtos em um sistema web, simulando o trabalho manual de um funcionário: abre o navegador, faz login, lê uma base de produtos e preenche o formulário de cadastro item por item, sem digitação manual.

Desenvolvido a partir do **Python Intensivão da Hashtag Treinamentos**, usando o sistema de demonstração do curso.

## O que o projeto faz

1. Abre o navegador (Microsoft Edge) pelo menu Iniciar do Windows
2. Acessa o sistema e faz login automaticamente
3. Lê a base de produtos do arquivo `produtos.csv` com **pandas**
4. Para cada linha da tabela, preenche os campos do formulário:
   código, marca, tipo, categoria, preço unitário, custo e observação
5. Trata campos vazios: se o produto não tem observação, o campo é pulado
6. Envia o cadastro, volta ao topo da página e repete até acabar a lista

A base de exemplo tem mais de 290 produtos (mouses, notebooks, celulares, televisões, relógios etc.).

## Tecnologias usadas

- **Python 3**
- **pyautogui**: controle de mouse e teclado
- **pandas**: leitura e manipulação da base de dados
- **openpyxl**: suporte a planilhas Excel, caso a base venha em `.xlsx`

## Estrutura

| Arquivo | Função |
|---|---|
| `codigo.py` | Script principal da automação |
| `util.py` | Utilitário que mostra a posição X, Y do mouse, para ajustar os cliques à sua tela |
| `produtos.csv` | Base de produtos a cadastrar |
| `requirements.txt` | Dependências do projeto |

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/notaneta/Automacao-Cadastro-Itens.git
   cd Automacao-Cadastro-Itens
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Ajuste as coordenadas de clique para a sua tela: rode `python util.py`, deixe o mouse sobre o campo desejado e anote a posição exibida. Depois, atualize os valores de `pyautogui.click(x=..., y=...)` no `codigo.py`.
4. Execute a automação:
   ```bash
   python codigo.py
   ```

> ⚠️ Enquanto o script roda, não mexa no mouse nem no teclado. Para interromper em emergência, leve o mouse para um dos cantos da tela (failsafe do pyautogui).

## O que aprendi

- Mapear um processo manual em passos antes de automatizar
- Ler e percorrer tabelas com pandas (`read_csv`, `index`, `loc`)
- Automatizar teclado e mouse com pyautogui
- Lidar com tempos de espera entre ações (`time.sleep` e `pyautogui.PAUSE`)
- Tratar valores vazios com `pandas.isna`

## Próximos passos

- Trocar as coordenadas fixas por automação baseada na página (ex.: Selenium), para funcionar em qualquer tela
- Tratar erros de cadastro e gerar um log dos itens cadastrados
- Ler a base direto de planilhas Excel

## Créditos

Baseado na aula do Python Intensivão da Hashtag Treinamentos.
