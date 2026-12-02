# Guia Completo de Validação do Projeto — Prato Cheio

**Disciplina:** Desenvolvimento Mobile (Instituto Vianna Júnior)  
**Equipe:** Igor Costa Pinto da Conceição e Nathália Oliveira Pires  
**Projeto:** Prato Cheio — Conectando Excedentes de Alimentos a Quem Precisa  

---

## Sumário Rápido (Use `Ctrl + F` durante a validação)

1. [ALERTA IMPORTANTE: Mapa das Pastas e Como Rodar Sem Erro](#1-alerta-importante-mapa-das-pastas-e-como-rodar-sem-erro)
2. [Pitch de 1 Minuto (O que falar ao apresentar o projeto)](#2-pitch-de-1-minuto-o-que-falar-ao-apresentar-o-projeto)
3. [Análise Técnica do App Mobile (Navegação, Componentes, Hooks e API)](#3-análise-técnica-do-app-mobile)
4. [Análise Técnica da API REST, Regras de Negócio, JWT e OAuth 2.0](#4-análise-técnica-da-api-rest-regras-de-negócio-jwt-e-oauth-20)
5. [MANUAL PRÁTICO: Se o Professor Pedir para Criar uma Tela na Hora](#5-manual-prático-se-o-professor-pedir-para-criar-uma-tela-na-hora)
   - [5.1. Criar uma Nova Aba Inferior (Bottom Tabs)](#51-como-criar-uma-nova-aba-inferior-bottom-tabs)
   - [5.2. Criar uma Nova Tela no Menu Lateral (Drawer)](#52-como-criar-uma-nova-tela-no-menu-lateral-drawer)
   - [5.3. Criar uma Nova Tela em Pilha (Stack — Simples ou com Parâmetro `[id]`)](#53-como-criar-uma-nova-tela-em-pilha-stack)
   - [5.4. Criar uma Nova Tela Consumindo a API (Etapa 2)](#54-como-criar-uma-nova-tela-consumindo-a-api-etapa-2)
   - [5.5. Bônus: Criar um Novo Componente ou Novo Endpoint na API](#55-bônus-criar-um-novo-componente-ou-novo-endpoint-na-api)
6. [Perguntas Clássicas do Professor na Validação + Respostas Prontas](#6-perguntas-clássicas-do-professor-na-validação--respostas-prontas)

---

## 1. ALERTA IMPORTANTE: Mapa das Pastas e Como Rodar Sem Erro

Antes de abrir o terminal na frente do professor, **preste muita atenção na estrutura atual da sua pasta**, pois existem versões diferentes do projeto organizadas aqui dentro:

| Pasta no Projeto | O que ela contém | Quando usar na validação |
| :--- | :--- | :--- |
| `./prato-cheio` (na raiz) | **App Mobile Etapa 1** (usa dados fixos/mockados no código, sem chamar API). | Se a validação for **somente do protótipo de navegação (Etapa 1)**. |
| `./prato-cheio-repo/prato-cheio` | **App Mobile Etapa 2 Completo** (integrado com API REST real, CRUD completo, tela de Editar, hooks de carregamento). | **Recomendado para a validação Mobile Etapa 2!** |
| `./prato-cheio-repo/prato-cheio-api` | **API REST da Etapa 2 Mobile** (Node + Express + JSON Database, pronta para o `usuario-demo` do app mobile sem exigir login JWT). | Rodar junto com `./prato-cheio-repo/prato-cheio`. |
| `./prato-cheio-api` (na raiz) | **API REST Completa com JWT + OAuth 2.0** (`POST`, `PUT`, `DELETE` e `/reservas` exigem header `Authorization: Bearer <token>`). | Rodar junto com `./prato-cheio-web` (validação de API/Segurança/Web). |
| `./prato-cheio-web` (na raiz) | **Interface Web (porta 3000)** com Login JWT, Fluxo OAuth 2.0, Monitor HTTP em tempo real e CRUD completo. | Rodar junto com `./prato-cheio-api` da raiz. |

> **CUIDADO NA HORA DE RODAR:**  
> Não misture o app mobile `./prato-cheio-repo/prato-cheio` com a API da raiz `./prato-cheio-api`! A API da raiz exige Token JWT para cadastrar/reservar e vai retornar erro `401 (Token de autenticação não informado)` no celular. Use os pares certos abaixo:

### Comandos Certos para Cada Validação

#### Opção A — Validar App Mobile Etapa 2 + API Própria (Par Completo Mobile)
**Terminal 1 (API):**
```powershell
cd prato-cheio-repo\prato-cheio-api
npm install
npm start
```
*(Sobe em `http://localhost:3333` — para rodar os testes automatizados: `npm test`)*

**Terminal 2 (App Mobile):**
```powershell
cd prato-cheio-repo\prato-cheio
npm install
npx expo start
```
*(Aperte `w` para abrir na Web ou leia o QR Code no Expo Go com celular na mesma rede Wi-Fi. Se precisar forçar o IP no PowerShell: `$env:EXPO_PUBLIC_API_URL="http://SEU_IP:3333"; npx expo start`)*

---

#### Opção B — Validar App Mobile Etapa 1 (Apenas Navegação com Mock)
```powershell
cd prato-cheio
npm install
npx expo start
```

---

#### Opção C — Validar API com JWT + OAuth 2.0 + Interface Web
**Terminal 1 (API com JWT/OAuth):**
```powershell
cd prato-cheio-api
npm install
npm start
```
**Terminal 2 (Interface Web):**
```powershell
cd prato-cheio-web
npm start
```
*(Acesse `http://localhost:3000` no navegador)*

---

## 2. Pitch de 1 Minuto (O que falar ao apresentar o projeto)

1. **O Problema:** Padarias, restaurantes, mercados e hortifrútis descartam diariamente alimentos próprios para consumo porque estão próximos do vencimento ou sobraram do dia, enquanto ONGs, abrigos e famílias enfrentam insegurança alimentar.
2. **A Solução (Prato Cheio):** Uma plataforma que conecta **Doadores** (que cadastram lotes excedentes rapidamente informando quantidade, validade e janela de retirada) e **Receptores** (ONGs/beneficiários que filtram alimentos próximos por categoria, visualizam urgência de vencimento e fazem a reserva para retirada).
3. **Arquitetura Mobile:** Desenvolvido em **React Native + Expo + TypeScript**, utilizando **Expo Router** (roteamento baseado em arquivos) combinando os **3 tipos de navegação** exigidos: **Stack** (pilha), **Drawer** (menu lateral) e **Bottom Tabs** (abas inferiores), além de componentização própria e tema centralizado (`AppTheme`).
4. **Arquitetura Backend:** API REST própria em **Node.js + Express**, estruturada em camadas com Orientação a Objetos (**Routes -> Services -> Repositories com herança -> JsonDatabase**), regras de negócio baseadas em tempo real (cálculo dinâmico de status *Urgente* e *Vencido*), testes automatizados e versão estendida com **JWT**, **RBAC** e **OAuth 2.0**.

---

## 3. Análise Técnica do App Mobile

*(Baseada na versão completa em `prato-cheio-repo/prato-cheio/src/`)*

### 3.1. Árvore de Navegação (Expo Router — File-based Routing)

No **Expo Router**, a estrutura de pastas dentro de `src/app/` define automaticamente as rotas do aplicativo. Pastas entre parênteses como `(drawer)` e `(tabs)` são **grupos de rotas** (organizam o layout sem aparecer na URL).

```mermaid
flowchart TD
    Root["src/app/_layout.tsx (Stack Raiz)"]
    Root --> DrawerGroup["(drawer)/_layout.tsx (Menu Lateral)"]
    Root --> Detalhes["detalhes/[id].tsx (Tela Stack Dinâmica)"]
    Root --> Editar["editar/[id].tsx (Tela Stack de Edição)"]

    DrawerGroup --> TabsGroup["(drawer)/(tabs)/_layout.tsx (Abas Inferiores)"]
    DrawerGroup --> Pedidos["(drawer)/pedidos.tsx (Minhas Doações e Reservas)"]
    DrawerGroup --> Sobre["(drawer)/sobre.tsx (Sobre o Projeto)"]

    TabsGroup --> Index["(tabs)/index.tsx (Lista de Alimentos)"]
    TabsGroup --> Doar["(tabs)/doar.tsx (Cadastrar Doação)"]
    TabsGroup --> Perfil["(tabs)/perfil.tsx (Meu Perfil)"]
```

#### Onde fica cada navegador no código:
1. **Stack Navigator (`src/app/_layout.tsx`):**
   - É o layout raiz envolvido por `<GestureHandlerRootView style={{ flex: 1 }}>` (obrigatório para gestos do Drawer).
   - Contém a entrada principal `(drawer)` (com `headerShown: false`) e empilha por cima as telas `detalhes/[id]` e `editar/[id]` quando o usuário toca em um item.
2. **Drawer Navigator (`src/app/(drawer)/_layout.tsx`):**
   - Usa `Drawer` de `'expo-router/drawer'`.
   - Registra 3 opções no menu lateral: `(tabs)` ("Início"), `pedidos` ("Minhas Doações & Reservas") e `sobre` ("Sobre o Projeto").
3. **Bottom Tabs Navigator (`src/app/(drawer)/(tabs)/_layout.tsx`):**
   - Usa `Tabs` de `'expo-router'`.
   - Registra as 3 abas principais no rodapé: `index` ("Alimentos"), `doar` ("Doar") e `perfil` ("Perfil"), mudando o ícone do `Ionicons` conforme a propriedade `focused`.

#### Como a navegação é disparada via código:
- **Ir para detalhes passando ID na rota:** `router.push(\`/detalhes/\${item.id}\`)` (em `index.tsx` e `pedidos.tsx`).
- **Ler o ID na tela de destino:** `const { id } = useLocalSearchParams<{ id: string }>()` (em `detalhes/[id].tsx` e `editar/[id].tsx`).
- **Voltar para a tela anterior da pilha:** `router.back()`.
- **Ir para a aba inicial após publicar doação:** `router.navigate('/')`.
- **Abrir o menu lateral pelo botão customizado:** `navigation.dispatch(DrawerActions.openDrawer())` (dentro de `src/components/app-header.tsx`).

---

### 3.2. Componentes Reutilizáveis (`src/components/`)

| Componente | Arquivo | O que faz e por que foi criado |
| :--- | :--- | :--- |
| **`AppHeader`** | `app-header.tsx` | Cabeçalho verde padrão com título, subtítulo, botão hambúrguer que abre o Drawer e slot opcional `rightAction`. |
| **`AlimentoCard`** | `alimento-card.tsx` | Card da `FlatList` que exibe categoria, `StatusBadge`, título, doador, quantidade, validade e dispara `onPress`. |
| **`AlimentoForm`** | `alimento-form.tsx` | **Destaque de boas práticas:** o mesmo formulário serve para **Cadastrar** (`doar.tsx`, sem prop `inicial`) e **Editar** (`editar/[id].tsx`, recebendo `inicial={alimento}`). |
| **`CategoriaPill`** | `categoria-pill.tsx` | Botão em formato pílula reutilizado para filtrar categorias, escolher tipo de doador, prazo em horas e alternar abas em `pedidos.tsx`. |
| **`SearchBar`** | `search-bar.tsx` | Campo de busca controlada (`value` + `onChangeText`) com botão de limpar (`X`). |
| **`StatusBadge`** | `status-badge.tsx` | Etiqueta colorida conforme o status (`Disponivel`, `Urgente`, `Reservado`, `Entregue`, `Vencido`, `Pendente`, `Concluida`, `Cancelada`). |
| **`Carregando` / `ErroCarregamento`** | `estado-tela.tsx` | Feedback visual durante requisições HTTP (`ActivityIndicator` e tela de erro com botão "Tentar novamente"). |

---

### 3.3. Hooks Customizados e Gerenciamento de Estado

- **`useState`:** Controla texto de busca (`busca`), categoria selecionada (`categoriaAtiva`), campos do formulário (`AlimentoForm`) e trava de botão durante envio (`enviando`) para evitar cliques duplos.
- **`useCarregar` (`src/hooks/use-carregar.ts`):**
  - **Ponto de ouro para explicar ao professor:** Em vez de usar um `useEffect` comum que roda só na montagem, o `useCarregar` usa **`useFocusEffect`** do `expo-router` combinado com `useCallback`.
  - **Por quê?** No Bottom Tabs, as abas permanecem montadas em segundo plano. Se o usuário cadastra um alimento na aba *Doar* e volta para a aba *Alimentos*, o `useFocusEffect` detecta que a tela ganhou foco novamente e refaz o `GET /alimentos` automaticamente (e ainda suporta *Pull-to-Refresh* na `FlatList` via `refreshing={atualizando}` e `onRefresh={recarregar}`).

---

### 3.4. Camada de Serviços HTTP no App (`src/services/`)

1. **`api.ts`:**
   - Descobre sozinho o endereço da API (`resolverUrlBase()`):
     1. Usa `process.env.EXPO_PUBLIC_API_URL` se configurada;
     2. Caso contrário, extrai o IP da máquina que roda o Metro Bundler via `Constants.expoConfig?.hostUri` (faz funcionar direto no celular físico com Expo Go!);
     3. Fallback: `http://10.0.2.2:3333` no emulador Android (IP especial que aponta para o `localhost` do PC hospedeiro) ou `http://localhost:3333` na Web/iOS.
   - Implementa **timeout de 8 segundos** usando `AbortController`.
   - Converte erros HTTP da API (`400`, `404`, `409`, `422`) na classe `ApiError` com getter `mensagemCompleta` que formata a lista de `detalhes` para exibir no `Alert.alert`.
2. **`alimentos-service.ts` (`AlimentosService`):** Métodos `listar(filtro)`, `obter(id)`, `criar(dados)`, `atualizar(id, dados)`, `excluir(id)`.
3. **`reservas-service.ts` (`ReservasService`):** Métodos `listarDoUsuario()`, `reservar(alimentoId)`, `concluir(id)`, `cancelar(id)`, `excluir(id)`.

---

## 4. Análise Técnica da API REST, Regras de Negócio, JWT e OAuth 2.0

### 4.1. Arquitetura em Camadas e POO (`prato-cheio-api/src/`)

```text
Routes (HTTP/Express)  ──►  Services (Regras de Negócio)  ──►  Repositories (CRUD/POO)  ──►  JsonDatabase (db.json)
```

- **Herança (POO):** `JsonRepository` (`src/repositories/JsonRepository.js`) implementa o CRUD genérico (`listar`, `buscarPorId`, `criar`, `atualizar`, `remover`). As classes `AlimentoRepository`, `ReservaRepository` e `UsuarioRepository` usam `extends JsonRepository` (reaproveitamento e especialização).
- **Injeção de Dependência e Testabilidade:** `criarApp({ db, relogio, jwtSecret })` em `src/app.js` recebe o banco e uma função `relogio` injetável, permitindo testar vencimento de alimentos nos testes automatizados (`test/api.test.js`) sem esperar horas reais passarem!
- **Seed Inteligente (`src/database/seed.js`):** Na primeira execução, se `data/db.json` não existir, cria 4 lotes iniciais com `validadeAte` calculada relativamente ao `new Date()` atual (`em(1.5)`, `em(2)`, `em(20)`, `em(72)` horas) — assim os dados de demonstração **nunca nascem vencidos**.
- **Tratamento Centralizado de Erros (`HttpError.js` + `errorHandler.js`):** Classes específicas `BadRequestError (400)`, `UnauthorizedError (401)`, `ForbiddenError (403)`, `NotFoundError (404)`, `ConflictError (409)` e `UnprocessableError (422)` são capturadas por um middleware único que devolve `{ erro, detalhes }`.

### 4.2. Regras de Negócio Principais (Decorar!)

1. **Status Calculado pelo Tempo (`AlimentoService.paraDTO`):**
   - Se o alimento está `Disponivel` no banco, a API calcula `restanteMs = validadeAte - agora`:
     - Se `restanteMs <= 0` -> vira **`Vencido`** (e fica oculto do `GET /alimentos` padrão, a menos que passe `?incluirVencidos=true`).
     - Se `restanteMs <= 3 horas` (`LIMITE_URGENTE_HORAS = 3`) -> vira **`Urgente`**.
2. **Ordenação por Prioridade Contra o Desperdício:** `GET /alimentos` ordena por `validadeAte` crescente (os que vencem mais cedo aparecem no topo).
3. **Máquina de Estados Alimento <-> Reserva (`ReservaService`):**
   - `POST /reservas`: Alimento muda de `Disponivel` para **`Reservado`**; reserva nasce **`Pendente`**.
   - `PATCH /reservas/:id` com `{"status": "Concluida"}`: Alimento vira **`Entregue`**.
   - `PATCH /reservas/:id` com `{"status": "Cancelada"}` (ou `DELETE` de reserva pendente): Alimento volta para **`Disponivel`** para outra ONG poder reservar!
4. **Travas de Integridade:**
   - O doador **não pode reservar a própria doação** -> retorna `422 Unprocessable Entity`.
   - Alimento vencido não pode ser reservado (`422`).
   - Alimento já `Reservado` ou `Entregue` não pode ser reservado de novo, nem editado (`409 Conflict`).
   - Alimento com reserva pendente não pode ser excluído (`409 Conflict`).

### 4.3. Autenticação JWT e OAuth 2.0 (Presentes em `./prato-cheio-api` da raiz)

- **Senhas seguras (`AuthService.js`):** Nunca salva senha em texto puro; gera `salt` aleatório de 16 bytes + derivação `crypto.scryptSync` e compara com `crypto.timingSafeEqual` (proteção contra *timing attack*).
- **JWT (`jsonwebtoken`):** `POST /auth/register` e `POST /auth/login` emitem token assinado com `sub` (ID do usuário), `email`, `nome`, `papel` (`doador` ou `receptor`) e validade de `2h`. Validado pelo `authMiddleware.js` no header `Authorization: Bearer <token>`.
- **OAuth 2.0 (`OAuthService.js`):**
  - **Authorization Code (`grant_type=authorization_code`):** `GET /oauth/authorize` valida `client_id` e `redirect_uri`, gera um `code` temporário (5 min) de **uso único** (deletado na troca conforme RFC 6749), e `POST /oauth/token` troca o `code` por um `access_token` Bearer.
  - **Client Credentials (`grant_type=client_credentials`):** Autenticação máquina-a-máquina validando `client_id` + `client_secret`.

---

## 5. MANUAL PRÁTICO: Se o Professor Pedir para Criar uma Tela na Hora

No Expo Router, criar uma tela nova tem sempre **2 passos simples**:
1. **Criar o arquivo `.tsx`** na pasta correspondente ao tipo de navegação desejado.
2. **Registrar `<Tabs.Screen>`, `<Drawer.Screen>` ou `<Stack.Screen>`** no arquivo `_layout.tsx` daquela pasta para definir título e ícone.

> **Dica:** Os códigos abaixo funcionam tanto em `./prato-cheio` (Etapa 1) quanto em `./prato-cheio-repo/prato-cheio` (Etapa 2), pois usam apenas `AppHeader`, `AppTheme` e componentes nativos já instalados!

---

### 5.1. Como Criar uma Nova Aba Inferior (Bottom Tabs)

**Exemplo de pedido do professor:** *"Crie uma 4ª aba chamada 'Dicas' (ou 'Avisos' / 'Ajuda') na barra inferior."*

#### Passo 1: Criar o arquivo da tela
Crie o arquivo: `src/app/(drawer)/(tabs)/dicas.tsx`

```tsx
import React, { useState } from 'react';
import { View, Text, StyleSheet, FlatList, TouchableOpacity } from 'react-native';
import { Ionicons } from '@expo/vector-icons';
import { AppHeader } from '@/components/app-header';
import { AppTheme } from '@/constants/app-theme';

interface DicaItem {
  id: string;
  titulo: string;
  descricao: string;
  icone: keyof typeof Ionicons.glyphMap;
}

const DICAS: DicaItem[] = [
  {
    id: '1',
    titulo: 'Verifique a Temperatura',
    descricao: 'Refeições prontas e laticínios devem ser mantidos refrigerados até o momento da retirada.',
    icone: 'thermometer-outline',
  },
  {
    id: '2',
    titulo: 'Embalagem Limpa e Lacrada',
    descricao: 'Separe os lotes em embalagens fechadas e identifique o horário em que foram preparados.',
    icone: 'cube-outline',
  },
  {
    id: '3',
    titulo: 'Respeite a Janela de Retirada',
    descricao: 'Combine e compareça dentro do horário estipulado pelo estabelecimento doador.',
    icone: 'time-outline',
  },
];

export default function DicasScreen() {
  const [curtidas, setCurtidas] = useState<Record<string, boolean>>({});

  const alternarCurtida = (id: string) => {
    setCurtidas((atual) => ({ ...atual, [id]: !atual[id] }));
  };

  return (
    <View style={styles.container}>
      <AppHeader
        title="Boas Práticas"
        subtitle="Segurança alimentar na doação"
      />

      <FlatList
        data={DICAS}
        keyExtractor={(item) => item.id}
        contentContainerStyle={styles.content}
        renderItem={({ item }) => {
          const marcada = !!curtidas[item.id];
          return (
            <View style={styles.card}>
              <View style={styles.headerRow}>
                <Ionicons name={item.icone} size={22} color={AppTheme.colors.primary} />
                <Text style={styles.titulo}>{item.titulo}</Text>
              </View>
              <Text style={styles.descricao}>{item.descricao}</Text>

              <TouchableOpacity
                style={[styles.botaoCheck, marcada && styles.botaoCheckAtivo]}
                onPress={() => alternarCurtida(item.id)}>
                <Ionicons
                  name={marcada ? 'checkmark-circle' : 'ellipse-outline'}
                  size={18}
                  color={marcada ? '#ffffff' : AppTheme.colors.primary}
                />
                <Text style={[styles.botaoTexto, marcada && styles.botaoTextoAtivo]}>
                  {marcada ? 'Lido e conferido' : 'Marcar como lido'}
                </Text>
              </TouchableOpacity>
            </View>
          );
        }}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: AppTheme.colors.background,
  },
  content: {
    padding: AppTheme.spacing.md,
  },
  card: {
    backgroundColor: AppTheme.colors.card,
    borderRadius: AppTheme.borderRadius.lg,
    padding: AppTheme.spacing.md,
    borderWidth: 1,
    borderColor: AppTheme.colors.border,
    marginBottom: 12,
  },
  headerRow: {
    flexDirection: 'row',
    alignItems: 'center',
    gap: 8,
    marginBottom: 6,
  },
  titulo: {
    fontSize: 16,
    fontWeight: 'bold',
    color: AppTheme.colors.textPrimary,
  },
  descricao: {
    fontSize: 14,
    color: AppTheme.colors.textSecondary,
    lineHeight: 20,
    marginBottom: 12,
  },
  botaoCheck: {
    flexDirection: 'row',
    alignItems: 'center',
    alignSelf: 'flex-start',
    gap: 6,
    paddingHorizontal: 12,
    paddingVertical: 6,
    borderRadius: AppTheme.borderRadius.full,
    borderWidth: 1,
    borderColor: AppTheme.colors.primary,
  },
  botaoCheckAtivo: {
    backgroundColor: AppTheme.colors.primary,
  },
  botaoTexto: {
    fontSize: 12,
    fontWeight: '600',
    color: AppTheme.colors.primary,
  },
  botaoTextoAtivo: {
    color: '#ffffff',
  },
});
```

#### Passo 2: Registrar no Layout das Abas
Abra `src/app/(drawer)/(tabs)/_layout.tsx` e adicione mais um `<Tabs.Screen>` antes de fechar `</Tabs>`:

```tsx
      <Tabs.Screen
        name="dicas"
        options={{
          title: 'Dicas',
          tabBarLabel: 'Dicas',
          tabBarIcon: ({ color, size, focused }) => (
            <Ionicons
              name={focused ? 'bulb' : 'bulb-outline'}
              size={size}
              color={color as string}
            />
          ),
        }}
      />
```
*(Atenção: o `name="dicas"` tem que ser exatamente o nome do arquivo `dicas.tsx` sem a extensão!)*

---

### 5.2. Como Criar uma Nova Tela no Menu Lateral (Drawer)

**Exemplo de pedido do professor:** *"Adicione uma tela de 'Dúvidas Frequentes (FAQ)' ou 'Pontos Parceiros' no menu lateral."*

#### Passo 1: Criar o arquivo na pasta `(drawer)`
Crie o arquivo: `src/app/(drawer)/faq.tsx`

```tsx
import React from 'react';
import { View, Text, StyleSheet, ScrollView } from 'react-native';
import { AppHeader } from '@/components/app-header';
import { AppTheme } from '@/constants/app-theme';

const PERGUNTAS = [
  {
    pergunta: 'Quem pode doar alimentos?',
    resposta: 'Padarias, restaurantes, supermercados, feirantes e pessoas físicas com alimentos dentro do prazo e em boas condições.',
  },
  {
    pergunta: 'Existe algum custo para reservar?',
    resposta: 'Não! Todas as doações no Prato Cheio são 100% gratuitas e solidárias.',
  },
  {
    pergunta: 'O que significa o status Urgente?',
    resposta: 'Significa que faltam 3 horas ou menos para o limite de retirada/validade daquele lote.',
  },
];

export default function FaqScreen() {
  return (
    <View style={styles.container}>
      <AppHeader
        title="Dúvidas Frequentes"
        subtitle="Tire suas dúvidas sobre o Prato Cheio"
      />

      <ScrollView contentContainerStyle={styles.content}>
        {PERGUNTAS.map((item, index) => (
          <View key={index} style={styles.card}>
            <Text style={styles.pergunta}>{item.pergunta}</Text>
            <Text style={styles.resposta}>{item.resposta}</Text>
          </View>
        ))}
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: AppTheme.colors.background },
  content: { padding: AppTheme.spacing.md },
  card: {
    backgroundColor: AppTheme.colors.card,
    borderRadius: AppTheme.borderRadius.lg,
    padding: AppTheme.spacing.md,
    borderWidth: 1,
    borderColor: AppTheme.colors.border,
    marginBottom: 12,
  },
  pergunta: {
    fontSize: 15,
    fontWeight: 'bold',
    color: AppTheme.colors.primaryDark,
    marginBottom: 6,
  },
  resposta: {
    fontSize: 14,
    color: AppTheme.colors.textSecondary,
    lineHeight: 20,
  },
});
```

#### Passo 2: Registrar no Layout do Drawer
Abra `src/app/(drawer)/_layout.tsx` e adicione antes de `</Drawer>`:

```tsx
      <Drawer.Screen
        name="faq"
        options={{
          drawerLabel: 'Dúvidas Frequentes',
          title: 'FAQ',
          drawerIcon: ({ size, color }) => (
            <Ionicons name="help-circle-outline" size={size} color={color as string} />
          ),
        }}
      />
```

---

### 5.3. Como Criar uma Nova Tela em Pilha (Stack)

**Exemplo de pedido do professor:** *"Quando clicar em 'Normas de Higiene e Doação' lá na tela de Perfil, em vez de mostrar um Alert, abra uma tela nova em Stack com botão de voltar!"* (Note que no seu `perfil.tsx` já existe exatamente esse botão chamando `handleAcaoEmBreve` — é um alvo clássico para o professor pedir!).

#### Passo 1: Criar o arquivo fora do `(drawer)`, direto em `src/app/`
Crie o arquivo: `src/app/normas.tsx`  
*(Se o professor pedir com parâmetro dinâmico, crie `src/app/normas/[id].tsx` e leia com `const { id } = useLocalSearchParams<{ id: string }>()`)*.

```tsx
import React from 'react';
import { View, Text, StyleSheet, ScrollView, TouchableOpacity } from 'react-native';
import { useRouter } from 'expo-router';
import { AppTheme } from '@/constants/app-theme';

export default function NormasScreen() {
  const router = useRouter();

  return (
    <ScrollView style={styles.container} contentContainerStyle={styles.content}>
      <View style={styles.card}>
        <Text style={styles.titulo}>Lei nº 14.016/2020 — Doação de Alimentos</Text>
        <Text style={styles.texto}>
          A legislação brasileira autoriza estabelecimentos dedicados à produção e ao fornecimento de alimentos a doarem excedentes não comercializados, desde que estejam dentro do prazo de validade e conservados adequadamente.
        </Text>

        <Text style={styles.subtitulo}>Checklist Obrigatório:</Text>
        <Text style={styles.item}>• Prazo de validade respeitado;</Text>
        <Text style={styles.item}>• Integridade e higiene da embalagem preservadas;</Text>
        <Text style={styles.item}>• Propriedades nutricionais e segurança sanitária mantidas.</Text>

        <TouchableOpacity style={styles.botaoVoltar} onPress={() => router.back()}>
          <Text style={styles.botaoVoltarTexto}>Voltar</Text>
        </TouchableOpacity>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: AppTheme.colors.background },
  content: { padding: AppTheme.spacing.md },
  card: {
    backgroundColor: AppTheme.colors.card,
    borderRadius: AppTheme.borderRadius.lg,
    padding: AppTheme.spacing.md,
    borderWidth: 1,
    borderColor: AppTheme.colors.border,
  },
  titulo: { fontSize: 17, fontWeight: 'bold', color: AppTheme.colors.textPrimary, marginBottom: 10 },
  subtitulo: { fontSize: 15, fontWeight: '700', color: AppTheme.colors.primaryDark, marginTop: 12, marginBottom: 6 },
  texto: { fontSize: 14, color: AppTheme.colors.textSecondary, lineHeight: 21 },
  item: { fontSize: 14, color: AppTheme.colors.textSecondary, marginBottom: 4 },
  botaoVoltar: {
    marginTop: 20,
    backgroundColor: AppTheme.colors.primary,
    paddingVertical: 12,
    borderRadius: AppTheme.borderRadius.md,
    alignItems: 'center',
  },
  botaoVoltarTexto: { color: '#ffffff', fontWeight: 'bold', fontSize: 15 },
});
```

#### Passo 2: Registrar no Stack Raiz (`src/app/_layout.tsx`)
Abra `src/app/_layout.tsx` e adicione dentro de `<Stack>`:

```tsx
        <Stack.Screen
          name="normas"
          options={{
            title: 'Normas de Higiene e Doação',
            headerShown: true,
          }}
        />
```

#### Passo 3: Navegar para ela a partir de qualquer tela (ex: `perfil.tsx`)
No componente de origem:
1. Importe `import { useRouter } from 'expo-router';`
2. Declare `const router = useRouter();` dentro do componente;
3. No `onPress` do botão, troque por:
```tsx
onPress={() => router.push('/normas')}
```

---

### 5.4. Como Criar uma Nova Tela Consumindo a API (Etapa 2)

*(Para usar em `prato-cheio-repo/prato-cheio` caso o professor peça uma tela nova que busque dados reais do backend, por exemplo: **"Crie uma tela que liste apenas os alimentos URGENTES vindos da API"**).*

Crie `src/app/(drawer)/urgentes.tsx` (e registre em `(drawer)/_layout.tsx` ou `(tabs)/_layout.tsx`):

```tsx
import React from 'react';
import { View, Text, StyleSheet, FlatList } from 'react-native';
import { useRouter } from 'expo-router';
import { AppHeader } from '@/components/app-header';
import { AlimentoCard } from '@/components/alimento-card';
import { Carregando, ErroCarregamento } from '@/components/estado-tela';
import { useCarregar } from '@/hooks/use-carregar';
import { alimentosService } from '@/services/alimentos-service';
import { AppTheme } from '@/constants/app-theme';

export default function UrgentesScreen() {
  const router = useRouter();

  const { dados, carregando, atualizando, erro, recarregar } = useCarregar(
    async () => {
      const todos = await alimentosService.listar();
      return todos.filter((item) => item.status === 'Urgente');
    },
    [],
  );

  return (
    <View style={styles.container}>
      <AppHeader
        title="Retirada Urgente"
        subtitle="Alimentos que vencem nas próximas 3 horas"
      />

      {carregando && dados === null ? (
        <Carregando texto="Buscando lotes urgentes..." />
      ) : erro && dados === null ? (
        <ErroCarregamento mensagem={erro} onTentar={recarregar} />
      ) : (
        <FlatList
          data={dados ?? []}
          keyExtractor={(item) => item.id}
          refreshing={atualizando}
          onRefresh={recarregar}
          contentContainerStyle={styles.lista}
          renderItem={({ item }) => (
            <AlimentoCard
              alimento={item}
              onPress={() => router.push(`/detalhes/${item.id}`)}
            />
          )}
          ListEmptyComponent={
            <Text style={styles.vazio}>Nenhum alimento urgente no momento.</Text>
          }
        />
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: AppTheme.colors.background },
  lista: { padding: AppTheme.spacing.md },
  vazio: { textAlign: 'center', color: AppTheme.colors.textMuted, marginTop: 40 },
});
```

---

### 5.5. Bônus: Criar um Novo Componente ou Novo Endpoint na API

#### A) Se pedir para criar um Componente Reutilizável (`src/components/resumo-banner.tsx`)
```tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { AppTheme } from '@/constants/app-theme';

interface ResumoBannerProps {
  total: number;
}

export function ResumoBanner({ total }: ResumoBannerProps) {
  return (
    <View style={styles.banner}>
      <Text style={styles.texto}>
        Total de lotes disponíveis agora: <Text style={styles.destaque}>{total}</Text>
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  banner: {
    backgroundColor: AppTheme.colors.primaryLight,
    padding: 10,
    borderRadius: AppTheme.borderRadius.md,
    marginBottom: 10,
  },
  texto: { fontSize: 13, color: AppTheme.colors.primaryDark },
  destaque: { fontWeight: 'bold' },
});
```

#### B) Se pedir para criar um Novo Endpoint na API (`GET /estatisticas`)
Em `src/app.js` da API (`prato-cheio-api` ou `prato-cheio-repo/prato-cheio-api`), basta adicionar logo abaixo da rota `/health`:
```js
  app.get('/estatisticas', (req, res) => {
    const alimentos = alimentoService.listar({ incluirVencidos: 'true' });
    const reservas = reservaService.listar();
    res.json({
      totalAlimentos: alimentos.length,
      disponiveis: alimentos.filter((a) => a.status === 'Disponivel').length,
      urgentes: alimentos.filter((a) => a.status === 'Urgente').length,
      totalReservas: reservas.length,
    });
  });
```

---

## 6. Perguntas Clássicas do Professor na Validação + Respostas Prontas

### 1. *"Como funcionam os 3 tipos de navegação juntos sem dar conflito?"*
**Resposta:** Usamos o **Expo Router** aninhando layouts: o `src/app/_layout.tsx` é uma **Stack** na raiz. Dentro dela, a tela principal é o grupo `(drawer)`, controlado por `(drawer)/_layout.tsx` (**Drawer**). E o primeiro item do Drawer é o grupo `(tabs)`, controlado por `(drawer)/(tabs)/_layout.tsx` (**Bottom Tabs**). Quando o usuário clica em um card na lista, chamamos `router.push('/detalhes/' + id)`, que empilha a tela de detalhes na Stack raiz por cima do Drawer/Tabs.

### 2. *"O que significam os parênteses em `(drawer)` e `(tabs)` e os colchetes em `[id].tsx`?"*
**Resposta:** No Expo Router:
- **Parênteses `(nome)`** criam um *Route Group* (grupo de layout): organizam a navegação com um `_layout.tsx` próprio sem adicionar `/(drawer)/` na URL da rota.
- **Colchetes `[id].tsx`** criam uma *Rota Dinâmica*: permitem passar qualquer ID na URL (ex: `/detalhes/3`) e capturar esse valor na tela usando `useLocalSearchParams()`.

### 3. *"Por que vocês usaram `FlatList` em vez de `ScrollView` com `.map()` na tela inicial?"*
**Resposta:** Porque a `FlatList` faz **virtualização** (renderiza sob demanda apenas os itens visíveis na tela), economizando memória em listas grandes, além de já oferecer suporte nativo a `ListEmptyComponent` (mensagem quando vazio) e *Pull-to-Refresh* (`refreshing` + `onRefresh`). Já o `ScrollView` usamos em formulários (`AlimentoForm`) e telas de conteúdo fixo (`Sobre`, `Perfil`, `Detalhes`).

### 4. *"Como o celular físico encontra o `localhost` do computador para acessar a API?"*
**Resposta:** No celular físico, `localhost` apontaria para o próprio celular, e não para o computador. Por isso, em `src/services/api.ts`, criamos a função `resolverUrlBase()`: ela primeiro verifica `EXPO_PUBLIC_API_URL`; se não houver, lê `Constants.expoConfig?.hostUri` do próprio Expo para descobrir automaticamente o IP da máquina na rede Wi-Fi e monta `http://<IP_DO_PC>:3333`. E no emulador Android ela usa o IP especial `10.0.2.2`.

### 5. *"Quando eu cadastro uma doação na aba 'Doar' e volto para a aba 'Alimentos', como a lista atualiza sozinha?"*
**Resposta:** Criamos o hook customizado `useCarregar` (`src/hooks/use-carregar.ts`) que usa `useFocusEffect` do `expo-router`. Como as abas ficam montadas em memória, um `useEffect` comum só rodaria uma vez; já o `useFocusEffect` dispara toda vez que a aba ganha foco novamente, recarregando os dados da API de forma silenciosa.

### 6. *"Onde há reutilização de componentes e tipagem no projeto?"*
**Resposta:** Todas as interfaces do domínio estão centralizadas em `src/types/alimento.ts` e as cores/espaçamentos em `src/constants/app-theme.ts`. O maior exemplo de reutilização é o `AlimentoForm` (`src/components/alimento-form.tsx`), que atende tanto a tela de **Cadastro (`POST /alimentos`)** quanto a tela de **Edição (`PUT /alimentos/:id`)**, mudando seu comportamento conforme recebe ou não a prop opcional `inicial`.

### 7. *"Quais regras de negócio estão no Backend e não apenas no Frontend?"*
**Resposta:** Toda validação crítica fica nos `Services` da API (`AlimentoService` e `ReservaService`):
- Cálculo automático de status `Urgente` (<= 3h) e `Vencido` (ocultado por padrão);
- Bloqueio para o doador não reservar a própria doação (`422`);
- Bloqueio de reserva dupla ou edição/exclusão de alimento já reservado (`409`);
- Transição sincronizada entre reserva e alimento (`Reservar -> Reservado`, `Concluir -> Entregue`, `Cancelar -> volta para Disponivel`).

### 8. *"Onde vocês aplicaram Orientação a Objetos no Backend?"*
**Resposta:** Nos repositórios, serviços e erros:
- **Herança:** `AlimentoRepository`, `ReservaRepository` e `UsuarioRepository` herdam os métodos CRUD da superclasse `JsonRepository`, e as classes de erro HTTP (`BadRequestError`, `NotFoundError`, `ConflictError`, etc.) herdam de `HttpError` (que estende `Error`).
- **Encapsulamento:** Uso de métodos privados (`#validar`, `#buscarOuFalhar`, `#verificarPermissao`) nas classes `AlimentoService`, `ReservaService` e `AuthService`.

---

## Checklist Rápido de 2 Minutos Antes de Chamar o Professor

- [ ] Conferir se subiu a **API certa** (`prato-cheio-repo/prato-cheio-api` para o app mobile Etapa 2, ou `prato-cheio-api` da raiz para a Web com JWT/OAuth).
- [ ] Testar `http://localhost:3333/health` no navegador e ver `{"status":"ok","servico":"prato-cheio-api"}`.
- [ ] Rodar `npm test` na pasta da API para mostrar todos os testes automatizados passando se ele perguntar.
- [ ] No App Mobile, testar o fluxo completo 1 vez:
  1. Filtrar por categoria e buscar por texto na Home;
  2. Abrir o Menu Lateral (Drawer) -> ir em *Sobre* e *Minhas Doações & Reservas*;
  3. Cadastrar um novo alimento na aba *Doar* -> ver ele aparecer na lista -> clicar nele -> *Editar* ou *Excluir*;
  4. Clicar em um alimento de outro doador (ex: Padaria Pão Nosso) -> *Reservar* -> ir em *Minhas Doações & Reservas* -> *Confirmar retirada* ou *Cancelar*.
