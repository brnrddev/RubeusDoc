## 1. Visão Geral

A página **Contatos** do CRM Rubeus é responsável pela gestão completa de pessoas/contatos, integrando funcionalidades de **CRM**, **telefonia VoIP**, **busca e filtros avançados**, **controle de permissões**, **suporte via chat** e **navegação entre módulos do sistema**.

---

## 2. Objetivo da Página

Permitir que o usuário:

* Cadastre, visualize e gerencie contatos
* Realize chamadas telefônicas diretamente pelo CRM
* Execute listas de ligações (discador automático)
* Busque e filtre contatos de forma avançada
* Navegue entre os módulos do CRM
* Acesse ajuda e suporte contextual

---

## 3. Estrutura da Página

### 3.1 Barra Superior (Toolbar)

Componente: `md-toolbar`

Funcionalidades:

* Logo da Rubeus (retorna à página inicial)
* Identificação da página atual: **Contatos**
* Menus principais do CRM
* Indicadores de estado (ex: VoIP)
* Menu de aplicativos
* Central de ajuda
* Menu do usuário logado

Menus disponíveis (dependem de permissão):

* Contatos
* Atividades
* Processos
* Estratégia
* Cadastros
* Estatísticas

---

## 4. Gestão de Contatos

### 4.1 Adicionar Contato

* Botão: **Adicionar**
* Ação: `cadastrarPessoa()`
* Função: abre o formulário de cadastro de um novo contato

### 4.2 Listagem de Contatos

* Exibe contatos conforme filtros e permissões
* Mostra contagem total de contatos exibidos

### 4.3 Busca Rápida

Componente: `search-box`

Funcionalidades:

* Seleção de campo de busca (ex: Nome)
* Campo de texto para pesquisa
* Botão de execução da busca

---

## 5. Filtros Avançados

Componente: `rb-filter`

Funcionalidades:

* Aplicar filtros pré-configurados (ex: Últimos 100 contatos)
* Editar filtros existentes
* Combinar múltiplas condições
* Filtrar por intervalo numérico ou texto
* Pesquisa dentro das opções de filtro

Ações principais:

* Aplicar filtro
* Editar filtro
* Resetar ou ajustar condições

---

## 6. Telefonia VoIP Integrada

Componente principal: `rb-voip`

### 6.1 Funcionalidades de Chamada

* Realizar chamadas
* Receber chamadas
* Encerrar chamadas
* Mutar / desmutar microfone
* Abrir teclado DTMF
* Enviar códigos (URA)
* Minimizar chamada ativa

### 6.2 Discador Automático (Fila de Ligações)

* Executar lista de contatos
* Pausar ligações
* Retomar ligações
* Cancelar fila
* Visualizar progresso da lista
* Alternar visualização da lista em execução

### 6.3 Estados de Chamada

* `free`: sem chamada ativa
* `calling`: discando
* `talking`: em conversa
* `waiting`: aguardando ação do usuário
* `stopped`: fila pausada
* `calling-another`: chamada ativa em outra aba

### 6.4 Identificação do Contato na Chamada

* Nome do contato
* Número de telefone
* Avatar ou foto
* Indicação de número desconhecido
* Seleção manual quando um número pertence a múltiplos contatos

---

## 7. Controle de Permissões

A página utiliza controle granular de permissões por meio de diretivas como:

* `rb-validar-permissoes`
* `rb-validar-permissoes-entidade`

Isso determina:

* Quais menus são exibidos
* Quais ações podem ser executadas
* Quais módulos o usuário pode acessar

---

## 8. Chat de Suporte Integrado

Ferramenta: **Freshchat**

Funcionalidades:

* Chat de suporte embutido
* Identificação automática do usuário
* Envio de dados contextuais:

  * Nome
  * Email
  * Telefone
  * ID do usuário
  * Plano contratado
  * Status da conta
* Avaliação de atendimento (CSAT)
* Personalização visual com branding Rubeus

---

## 9. Menu de Aplicativos

Componente: `menu-apps`

Função:

* Acesso a aplicativos e integrações externas
* Estrutura preparada para expansão via plugins ou módulos adicionais

---

## 10. Central de Ajuda

Funcionalidades:

* Acesso à base de conhecimento
* Exibição de notificações ou novidades
* Indicador de mensagens não lidas

---

## 11. Menu do Usuário

Informações exibidas:

* Foto ou avatar
* Nome do usuário
* Identificação adicional (ex: organização ou perfil)

Possíveis ações (inferidas):

* Acesso ao perfil
* Configurações pessoais
* Logout

---

## 12. Considerações Finais

A página **Contatos** do CRM Rubeus é um módulo central do sistema, combinando:

* CRM completo de pessoas
* Telefonia VoIP nativa
* Alta personalização por permissões
* Experiência integrada de suporte

Ela foi projetada para equipes comerciais e operacionais que necessitam de **produtividade**, **contexto** e **comunicação direta** com contatos, tudo em um único ambiente.
