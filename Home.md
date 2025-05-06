# 🗳️ Sistema de Votação

Sistema de votação online desenvolvido como Trabalho de Graduação da **FATEC Registro**. A aplicação permite criar, gerenciar e participar de eleições internas ou públicas, garantindo segurança, autenticidade e integridade dos votos.

---

## 🎯 Objetivos do Projeto

- 📈 Permitir o **acompanhamento em tempo real** dos resultados de votação.
- 🔐 Garantir **segurança, integridade e auditabilidade** dos votos.
- 👩‍💻 Fornecer uma interface acessível e responsiva para todos os perfis de usuários.
- 📊 Exibir **relatórios analíticos** e históricos completos para fins administrativos e acadêmicos.

---
---

## 🚀 Tecnologias Utilizadas

### Front-end
- **Next.js**
- **React.js**
- **JavaScript (ES6+)**
- **Axios**
- **HTML5 + CSS3**


### Back-end
- **Node.js**
- **Express.js**
- **PostgreSQL**
- **CORS**


---
## 🖼️ Exemplo Visual
![Image](https://github.com/user-attachments/assets/c87c7359-fca6-486b-9b3b-92e6dbd3c30d)

---

## 📦 Componentes do Sistema

### 🧠 `dash-be` (Back-end)
- Recebe dados atualizados via webhook.
- Expõe endpoints REST.
- Mantém conexão ativa via SSE com o front-end.
- Consulta o banco de dados PostgreSQL.

### 💻 `dash-fe` (Front-end)
- Interface de visualização dos resultados.
- Conecta-se ao back-end via API REST e SSE.
- Exibe painéis, gráficos e rankings em tempo real.

### 🗄️ Banco de Dados (PostgreSQL)
- Armazena eventos, votações, candidatos, votos e registros de usuários.

### 🌐 Webhooks (Integração)
- Listener que captura votos e envia atualizações ao sistema principal.

---

## ⚙️ Como Rodar o Projeto

### 🖥️ Pré-requisitos

- Node.js (>= 18.x)
- PostgreSQL
- Docker (opcional)

### 🔙 Back-end

```bash
cd backend

# Instalar dependências
npm install

# Criar arquivo de variáveis ambiente
cp .env.example .env
env
    PORT=5000
    DB_USERNAME=postgres
    DB_PASSWORD=admin
    DB_HOST=bd
    DB_NAME=postgresbd
    DB_PORT=5432

# Iniciar servidor de desenvolvimento
npm start
```
### 🔜 Front-end
```


cd frontend

# Instalar dependências
npm install

# Criar arquivo de variáveis ambiente
cp .env.example .env.local

# Iniciar servidor de desenvolvimento
npm run dev

```

## 🔧 Arquitetura do Sistema

![Image](https://github.com/user-attachments/assets/342bcb50-8147-483b-be23-a01806ff6478)

## Diagrama de Sequência

![Image](https://github.com/user-attachments/assets/175fc8c6-2b18-4515-9a57-9dacdaa79297)

## 📚Documentação API

### 1. Listar Eventos Internos Ativos
- **Endpoint**: `GET /v1/dashboard/interno/ativo`
- **Propósito**: Recupera dados de todos os eventos internos ativos, incluindo total de alunos, votos válidos, votos pendentes, candidatos ativos e votos por dia, para preencher o dashboard interno.
- **Exemplo de Resposta**:
  ```json
  {
    "id_evento": 1,
    "tipo_evento": "Interno",
    "nome_evento": "Representante de Classe",
    "descricao_evento": "Eleição para representante da turma DSM1",
    "status_evento": "Ativo",
    "curso_semestre": "DSM1",
    "ano_semestre": "2025/1",
    "data_inicio": "2025-04-01T03:00:00.000Z",
    "data_fim": "2025-04-30T03:00:00.000Z",
    "total_alunos": "33",
    "votos_validos": "12",
    "votos_pendentes": "21",
    "candidatos_ativos": "3",
    "votos_por_dia": [
      {
        "data": "2025-04-21",
        "qtd_votos": 12
      }
    ]
  }
  ```
    
  ### 2. Detalhes de Evento Interno por Curso/Semestre
- **Endpoint**: `GET /v1/dashboard/interno/ativo/curso/:curso_semestre`
- **Propósito**: Retorna dados detalhados de um evento interno ativo para um curso/semestre específico, incluindo informações dos candidatos e log de votos, para exibição detalhada no dashboard.
- **Exemplo de Resposta**:
```json
{
  "id_evento": 1,
  "tipo_evento": "Interno",
  "nome_evento": "Representante de Classe",
  "descricao_evento": "Eleição para representante da turma DSM1",
  "status_evento": "Ativo",
  "curso_semestre": "DSM1",
  "ano_semestre": "2025/1",
  "data_inicio": "01/04/2025",
  "data_fim": "30/04/2025",
  "total_alunos": "33",
  "votos_validos": "12",
  "votos_pendentes": "21",
  "candidatos_ativos": "3",
  "votos_por_dia": [
    {
      "data": "21/04/2025",
      "qtd_votos": 12
    }
  ],
  "candidatos": [
    {
      "id_representante": 1,
      "descricao_campanha": "Campanha do aluno 15",
      "representante_situacao": "Ativo",
      "nome": "Usuario 15",
      "curso_semestre": "DSM1",
      "foto_url": null,
      "qtd_votos_recebidos": 3
    }
  ],
  "log_votos": [
    {
      "id_voto": 1,
      "data_hora_voto": "21/04/2025 21:19:08",
      "id_aluno_votante": 1,
      "nome_votante": "Usuario 1",
      "curso_semestre_votante": "DSM1",
      "foto_url_votante": null,
      "id_aluno"
 ```

  ### 3. Logs de Votos por ID do Evento
- **Endpoint**: `GET /v1/votos/interno/logs/idevento/:id_evento`
- **Propósito**: Recupera o log de votos de um evento interno específico, identificado pelo ID do evento, para auditoria ou análise detalhada.
- **Exemplo de Resposta**:
```json
{
  "id_voto": 1,
  "data_hora_voto": "21/04/2025 21:19:08",
  "id_aluno_votante": 1,
  "nome_votante": "Usuario 1",
  "curso_semestre_votante": "DSM1",
  "foto_url_votante": null,
  "id_aluno_representante": 15,
  "nome_representante": "Usuario 15",
  "curso_semestre_representante": "DSM1",
  "id_evento": 1,
  "nome_evento": "Representante de Classe"
}
```

  ### 4. Listar Todos os Eventos
- **Endpoint**: `GET /eventos`
- **Propósito**: Retorna uma lista de todos os eventos (ativos ou não), útil para visualização geral ou filtros adicionais no frontend.
- **Exemplo de Resposta**:
```json
{
  "evento_id_evento": 1,
  "evento_tipo_evento": "Interno",
  "evento_nome_evento": "Representante de Classe",
  "evento_descricao_evento": "Eleição para representante da turma DSM1",
  "evento_status_evento": "Ativo",
  "evento_curso_semestre": "DSM1",
  "evento_ano_semestre": "2025/1",
  "data_inicio": "01/04/2025",
  "data_fim": "30/04/2025",
  "data_criacao": "18/04/2025",
  "data_alteracao": "18/04/2025"
}
```

  ### 5. Listar Eventos por Status
- **Endpoint**: `GET /eventos/status/:statusEvento`
- **Propósito**: Filtra eventos por status (ex.: "Ativo"), permitindo visualizar eventos com um estado específico.
- **Exemplo de Resposta**:
```json
{
  "evento_id_evento": 1,
  "evento_tipo_evento": "Interno",
  "evento_nome_evento": "Representante de Classe",
  "evento_descricao_evento": "Eleição para representante da turma DSM1",
  "evento_status_evento": "Ativo",
  "evento_curso_semestre": "DSM1",
  "evento_ano_semestre": "2025/1",
  "data_inicio": "01/04/2025",
  "data_fim": "30/04/2025",
  "data_criacao": "18/04/2025",
  "data_alteracao": "18/04/2025"
}
```

  ### 6. Listar Eventos por Tipo
- **Endpoint**: `GET /eventos/tipo/:tipoEvento`
- **Propósito**: Filtra eventos por tipo (ex.: "Interno"), útil para segmentar eventos por categoria.
- **Exemplo de Resposta**:
```json
{
  "evento_id_evento": 1,
  "evento_tipo_evento": "Interno",
  "evento_nome_evento": "Representante de Classe",
  "evento_descricao_evento": "Eleição para representante da turma DSM1",
  "evento_status_evento": "Ativo",
  "evento_curso_semestre": "DSM1",
  "evento_ano_semestre": "2025/1",
  "data_inicio": "01/04/2025",
  "data_fim": "30/04/2025",
  "data_criacao": "18/04/2025",
  "data_alteracao": "18/04/2025"
}
```

  ### 7. Listar Eventos por Status e Tipo
- **Endpoint**: `GET /eventos/status/:statusEvento/tipo/:tipoEvento`
- **Propósito**: Filtra eventos combinando status e tipo (ex.: "Ativo" e "Interno"), para consultas mais específicas.
- **Exemplo de Resposta**:
```json
{
{
  "evento_id_evento": 1,
  "evento_tipo_evento": "Interno",
  "evento_nome_evento": "Representante de Classe",
  "evento_descricao_evento": "Eleição para representante da turma DSM1",
  "evento_status_evento": "Ativo",
  "evento_curso_semestre": "DSM1",
  "evento_ano_semestre": "2025/1",
  "data_inicio": "01/04/2025",
  "data_fim": "30/04/2025",
  "data_criacao": "18/04/2025",
  "data_alteracao": "18/04/2025"
}
}
```