# CPTM - Plataforma de Formulario de Efluentes

## 1) Visao Geral do Projeto

Este projeto implementa um sistema completo de registro, acompanhamento e sincronizacao de formularios ambientais de efluentes (FDC-EEA.EF), com foco em operacao mobile e resiliencia offline.

A solucao e dividida em dois sistemas:

- Frontend PWA (Vue 3): captura de dados em campo, operacao offline, fila de sincronizacao e UX mobile-first.
- Backend API (ASP.NET Core): regras de negocio, persistencia no Oracle, autenticacao e endpoints REST.

## 2) Objetivo de Negocio

Permitir que equipes de campo registrem inspecoes/formularios mesmo sem internet, mantendo rastreabilidade dos dados e sincronizando com o banco oficial quando houver conectividade.

Ganhos principais:

- Continuidade operacional em ambiente com sinal instavel.
- Integridade de dados com confirmacao de sincronizacao.
- Padronizacao de cadastro conforme modelo FDC-EEA.EF.

## 3) Arquitetura Geral

Fluxo ponta a ponta:

`Usuario (mobile/PWA) -> Vue + Pinia -> IndexedDB (rascunhos/fila/fotos) -> Sync Engine -> API .NET -> EF Core -> Oracle`

### 3.1 Camadas e responsabilidades

- Interface (Frontend): formularios, dashboard, autenticacao e feedback de status.
- Persistencia local (Frontend): salva rascunhos, fila e fotos em IndexedDB.
- Orquestracao de sincronizacao (Frontend): decide quando enviar, reenvia com retry e trata conflitos.
- API (Backend): valida, cria/atualiza/exclui formularios e responde em JSON.
- Persistencia oficial (Backend): grava dados do formulario e fotos no Oracle.

## 4) Frontend (CPTM_Frontend)

Stack principal:

- Vue 3
- Pinia
- Vue Router
- Vite
- Vite PWA
- Tailwind/PostCSS

### 4.1 Caracteristicas importantes

- Mobile-first com navegação por views.
- PWA com service worker.
- Arquitetura offline-first real.
- Sincronizacao somente com confirmacao de API.

### 4.2 Modulos essenciais para funcionamento

- `src/stores/inspecoes.js`
  - Orquestra ciclo de vida da inspecao local (rascunho -> fila -> sincronizado).
- `src/services/offlineDb.js`
  - Camada IndexedDB para formularios/fila/metadados.
- `src/services/offlineMedia.js`
  - Persistencia de fotos em Blob e serializacao para envio.
- `src/services/syncEngine.js`
  - Regras de envio, retry e resolucao de conflitos operacionais.
- `src/services/api.js`
  - Cliente HTTP, DTOs, tratamento de erros e health check.
- `src/sw.js`
  - Service worker da PWA e gatilhos de sincronizacao.
- `src/router/index.js`
  - Controle de rotas, autenticacao e perfis (inclui area gestor).

### 4.3 Estados de sincronizacao (chave para a apresentacao)

- `rascunho`
- `pendente_sync`
- `sincronizando`
- `sincronizado`
- `erro_sync`

Regra critica: um item so vira `sincronizado` apos resposta positiva da API.

### 4.4 Configuracao critica do Frontend

Arquivo `.env`:

```env
VITE_API_BASE_URL=http://localhost:5000
```

Se esta URL apontar para porta errada, o frontend apresenta falha de rede no login e na sincronizacao.

### 4.5 Como executar o Frontend

```bash
cd CPTM_Frontend
npm install
npm run dev
```

Scripts disponiveis:

- `npm run dev`
- `npm run build`
- `npm run preview`
- `npm run test`

## 5) Backend (CPTM_Backend)

Stack principal:

- ASP.NET Core Web API
- Entity Framework Core
- Oracle EF Provider
- Swagger (OpenAPI)

### 5.1 Caracteristicas importantes

- API REST para CRUD do formulario de efluentes.
- Health endpoint para validacao de disponibilidade.
- CORS configuravel para frontend web.
- Autenticacao por endpoints de registro/login.

### 5.2 Arquivos e componentes essenciais

- `Program.cs`
  - Configura servicos, CORS, controllers, Swagger e health checks.
- `Data/AppDbContext.cs`
  - Contexto EF Core e mapeamento das entidades.
- `Controllers/FormularioEfluenteController.cs`
  - Endpoints CRUD do formulario com paginacao.
- `Controllers/AuthController.cs`
  - Endpoints de autenticacao (`register` e `login`).
- `Models/FormularioEfluente.cs`
  - Entidade principal do formulario (TB_FDC_EEA_EF).
- `Database/V1__create_tables.sql`
  - Script de criacao de tabelas, sequencias, triggers e indices.
- `appsettings.json`
  - Connection string Oracle, CORS e configuracoes gerais.

### 5.3 Configuracao critica do Backend

`appsettings.json` (exemplo):

- `ConnectionStrings:OracleDB`
- `Cors:AllowedOrigins` (deve incluir a origem do frontend)

Exemplo local tipico:

- Backend: `http://localhost:5000`
- Frontend: `http://localhost:5173`

### 5.4 Como executar o Backend

```bash
cd CPTM_Backend
dotnet restore
dotnet run
```

## 6) API - Guia Educativo

Base URL local (padrao do projeto):

- `http://localhost:5000`

### 6.1 Endpoints de saude

- `GET /health`
  - Uso: frontend valida se o backend esta operacional antes de iniciar sincronizacao.

### 6.2 Endpoints de autenticacao

- `POST /api/auth/register`
  - Cria usuario.
  - Validacoes basicas: nome, e-mail valido, senha minima e confirmacao.
- `POST /api/auth/login`
  - Autentica usuario e retorna dados de perfil.

### 6.3 Endpoints de formularios de efluente

- `GET /api/formularios-efluente?pagina=1&tamanho=20`
  - Lista paginada, ordenada por data de cadastramento.
- `GET /api/formularios-efluente/{chavePrimaria}`
  - Busca formulario completo com fotos.
- `POST /api/formularios-efluente`
  - Cria formulario novo.
  - `ChavePrimariaMa` e gerada no backend.
- `PUT /api/formularios-efluente/{chavePrimaria}`
  - Atualiza formulario existente.
  - Faz substituicao completa das fotos.
- `DELETE /api/formularios-efluente/{chavePrimaria}`
  - Remove formulario e fotos associadas.

## 7) Fluxo Offline-First (Passo a Passo)

1. Usuario preenche formulario no app.
2. Frontend salva dados localmente no IndexedDB.
3. Se estiver offline, registro fica em fila (`pendente_sync`).
4. Ao detectar conectividade + backend saudavel (`/health`), o sync engine tenta envio.
5. API confirma persistencia no Oracle.
6. Frontend atualiza status para `sincronizado`.
7. Em falha, item permanece em fila com `erro_sync` e pode ser reenviado.

## 8) Pontos que mais importam para o bom funcionamento

- URL da API no frontend deve estar correta (`VITE_API_BASE_URL`).
- Backend precisa estar de pe com acesso ao Oracle.
- CORS deve permitir a origem do frontend.
- Banco Oracle deve conter estrutura criada pelos scripts da pasta `Database`.
- Health check deve responder antes de tentar sincronizar em lote.
- Sincronizacao depende dos estados locais corretos (`syncStatus`, fila, retry).

## 9) Roteiro de apresentacao (sugestao)

1. Contexto e problema de campo (internet instavel).
2. Arquitetura offline-first e fluxo ponta a ponta.
3. Demo do frontend: preencher, salvar offline, status de sincronizacao.
4. Demo do backend/API: health, auth e CRUD de formulario.
5. Evidencia de resiliencia: retry, fila e confirmacao de envio.
6. Encerramento com ganhos operacionais e rastreabilidade.

## 10) Checklist rapido de validacao

- Frontend abre e autentica com API local.
- Registro e criado offline sem perder dados.
- Fotos sao persistidas localmente.
- Sincronizacao muda de `pendente_sync` para `sincronizado` apos confirmacao.
- Consulta do formulario no backend retorna os dados esperados.

---

Documento preparado para uso tecnico e para apresentacao executiva do projeto.