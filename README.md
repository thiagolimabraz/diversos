# GESTÃO OPERACIONAL

Sistema web da **Print** para gestão de equipes e operações: feedbacks e planos de ação por funcionário, tratativa de excesso de velocidade, protocolos de freelancers, cadastro de agregados e rotas Amazon.

O sistema é **um único arquivo HTML** (`index.html`). Não precisa de servidor, banco de dados nem instalação.

---

## Como usar

### Abrir o sistema
- **No computador:** baixe o `index.html` e abra com um duplo clique no navegador (Chrome, Edge ou Firefox).
- **Pela internet (GitHub Pages):** em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`. O sistema fica em `https://thiagolimabraz.github.io/GEST-O-OPERACIONAL/`.

> É preciso ter internet na primeira abertura, porque as bibliotecas de PDF e de planilha são carregadas de um CDN (veja "Tecnologias").

### Primeiro acesso
Na primeira vez, a tela de login pede para **criar o usuário e a senha** (mínimo de 4 caracteres). Nas próximas vezes, basta entrar com eles. O botão **Sair** fica no cabeçalho.

### Tela inicial
Mostra um cartão por departamento, com o número de funcionários, de feedbacks e o percentual do plano concluído. Clique em **Acessar** para abrir o departamento. O botão **🔧** (chave de ferramentas) abre as configurações.

---

## Funcionalidades

### Em todos os departamentos
- **Ficha do funcionário** com nome, setor e função.
- **Feedbacks:** ponto forte ou a desenvolver, com data.
- **Plano de ação do gestor:** meta, ações, responsável, prazo (destaque para prazos vencidos) e status.
- **Visão do funcionário:** autoavaliação, dificuldades e necessidades, metas e expectativas, e ciência do funcionário.
- **Exportar PDF** da ficha, com o logo da Print, os feedbacks, o plano, a visão do funcionário e linhas de assinatura.
- **Gráfico** de funcionários por função.

### Configurações (🔧 na tela inicial)
- Adicionar, renomear, reordenar e excluir departamentos.
- **Backup:** baixar todos os dados em `.json` e restaurar depois.

> Os recursos especiais dependem do começo do nome do departamento: **Operações**, **Motorista**, **Agregado** e **Freelance**. Mantenha esses começos ao renomear.

### Operações
- Lista suspensa com campo de pesquisa para escolher o funcionário.
- Campo **Observações da funcionária** nos feedbacks, que sai no PDF.

### Motorista
- **Tratativa de excesso de velocidade:** registro da ocorrência (motorista, placa, data, local, velocidade e limite).
- Classificação pelo art. 218 do CTB (média, grave ou gravíssima) e contagem de reincidência.
- **Plano de ação sugerido** conforme a gravidade, com status por ação e relatório em PDF.

### Freelance
- **Importar planilha** (`.xlsx`, `.xls` ou `.csv`) com mapeamento de colunas: ID, filial, motorista, valor, situação e data.
- A importação **remove IDs duplicados** e acrescenta as informações novas. Há botão para desfazer a última importação.
- **Dashboard TOP 20** de motoristas com mais viagens (contadas por ID de lançamento únicos), com filtros de **filial, mês e data**.
- **Protocolo** em PDF e Excel, com total de motoristas, valor total e assinatura do responsável.
- **Termo de recebimento e aceite** em PDF, com fichas e valor por filial, responsáveis pela conferência e pelo recebimento, e **número de protocolo** automático (`FL-AAAA-00001`) a cada documento.
- A lista de motoristas fica oculta e só aparece ao pesquisar.

### Agregado
- **Cadastro de agregados** (nome, cidade, celular, fixo e observações), com lista pesquisável. O celular abre o **WhatsApp Web**.
- **Busca de agregados no Google e no Google Maps** por endereço, cidade, região e tipo de veículo.
- **Rotas Amazon:** cadastro de código e cidade, com pesquisa, edição e **importação de planilha**.

---

## Onde ficam os dados

Os dados ficam **no navegador de cada pessoa** (`localStorage`), não no repositório nem em um servidor. Isso significa:

- cada computador ou navegador tem os seus próprios dados;
- limpar os dados do navegador apaga tudo;
- para levar os dados para outro computador, use **Backup** nas configurações (🔧) e restaure no destino.

Faça backups com frequência.

---

## Segurança

O login é uma **trava na tela**, não uma proteção real. A senha fica guardada só como código embaralhado (hash) no navegador, e quem tiver acesso ao aparelho consegue contornar ou redefinir o acesso.

Se o sistema for publicado em um endereço público (como o GitHub Pages), qualquer pessoa com o link consegue abrir a tela. Os dados cadastrados continuam locais, mas não use esta versão para guardar informações que exijam proteção de verdade. Para isso é preciso um servidor com contas de usuário e banco de dados.

---

## Tecnologias

- HTML, CSS e JavaScript puros, em um único arquivo.
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, para gerar PDFs.
- [SheetJS](https://sheetjs.com/) 0.18.5, para ler e gerar planilhas.
- Ambas carregadas de `cdnjs.cloudflare.com`.

## Limitações conhecidas

- Sem compartilhamento de dados entre pessoas.
- Sem recuperação de senha por e-mail (existe apenas a redefinição local, que não apaga os dados).
- A busca de agregados abre o Google em uma nova aba. O sistema não traz os resultados para dentro da tela.

---

© Print, Plataforma Operacional.
