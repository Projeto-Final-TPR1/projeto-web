# rumo. — Loja de Pacotes de Viagem (Front-end)

> **Projeto Acadêmico** desenvolvido no curso de **Análise e Desenvolvimento de Sistemas (ADS)** do **IFSP**.

* **Aplicação online:** [https://projeto-web-woad.vercel.app](https://projeto-web-woad.vercel.app)
* **API em produção:** [https://projeto-api-0n85.onrender.com](https://projeto-api-0n85.onrender.com)
* **Repositório da API (Back-end):** [Projeto-Final-TPR1/projeto-api](https://github.com/Projeto-Final-TPR1/projeto-api)

Aplicação web em **Angular 20** para venda de pacotes de viagem fechados, onde o cliente escolhe o destino, a data de saída e a quantidade de viajantes. Consome a API REST em PHP + MySQL.

---

## Telas e Rotas

**Área do Cliente**
* **`/` e `/pacotes`:** catálogo com busca, chips de categoria, filtros (`destino`, `mes`, `viajantes`, `preco_max`, `duracao`, `cidade_saida`, `inclui`) e ordenação.
* **`/pacotes/:id`:** detalhes do pacote com galeria de fotos, roteiro dia a dia, itens inclusos/não inclusos, escolha de data de saída (com controle de vagas) e viajantes.
* **`/carrinho`:** alteração de viajantes, remoção de itens, prévia de disponibilidade em tempo real (`GET /pedidos/previa/{carrinhoId}`) e finalização de compra.
* **`/pedidos/:id/confirmado` e `/pedidos/:id`:** tela de confirmação ("Viagem reservada!") e visualização detalhada do pedido.
* **`/minhas-viagens`:** destaque para a próxima viagem e histórico de pedidos do usuário atual.
* **`/cadastro` e `/perfil`:** criação de conta com preenchimento automático de endereço via ViaCEP e visualização de perfil (somente leitura).

**Painel Administrativo** *(acesso pelo rodapé)*
* **`/admin/pedidos`:** listagem geral de pedidos com busca e filtro por período (agrega o histórico de todos os clientes).
* **`/admin/clientes` e `/admin/clientes/:id`:** lista de clientes cadastrados e tela individual com dados e pedidos do cliente.
* **`/admin/pacotes` e `/admin/pacotes/novo`:** gerenciamento de pacotes ativos e formulário completo para cadastro de novos pacotes (saídas, roteiro e links de fotos).

---

## Tecnologias e Infraestrutura

| Camada | Tecnologias | Hospedagem |
| :--- | :--- | :--- |
| **Front-end** | Angular 20 (Standalone, Signals, `inject()`, Lazy Loading), TypeScript, Angular Material (ícones e tooltips), CSS3 próprio (`styles.css`) | **Vercel** (`vercel.json` para rotas SPA) |
| **Back-end** | PHP 8.2 (API REST em Docker, fuso `America/Sao_Paulo`) | **Render** (Oregon, EUA) |
| **Banco de Dados** | MySQL (conexão segura TLS) | **TiDB Cloud** |
| **Integrações** | ViaCEP API (consulta de endereço por CEP) | — |

---

## Estrutura do Projeto

```text
src/
├── environments/environment.ts   # URL da API, usuário padrão e ViaCEP
├── styles.css                    # Variáveis globais de cores, tipografia e layout
└── app/
    ├── app.config.ts             # HttpClient, rotas e locale pt-BR
    ├── app.routes.ts             # Rotas lazy (loadComponent) com layouts de loja e admin
    ├── model/                    # Interfaces TypeScript compatíveis com a API
    ├── core/                     # Header, footer, SessaoService, AvisoService e tratamento de erros
    ├── shared/                   # Componentes reutilizáveis, pipes, máscaras, validadores e datas locais
    └── features/                 # Módulos: pacotes, carrinho, pedidos, usuarios e admin
```


> **Configuração da API:** o endereço do back-end fica centralizado em `src/environments/environment.ts`. Em produção ele aponta para `https://projeto-api-0n85.onrender.com`; para testar com a API local, basta alterar `apiUrl` para `http://localhost:8000`.

---

## Regras e Observações de Uso

* **Primeiro acesso:** a API no plano gratuito do Render hiberna após 15 minutos de inatividade e pode levar de 30 a 50 segundos para responder na primeira requisição.
* **Usuário padrão (sem login):** a API não possui autenticação. O front-end salva no `localStorage` apenas `rumo_usuario_id` (inicia em `1`, Mariana Alves) e `rumo_carrinho_id`, sem armazenar senhas. Ao cadastrar uma nova conta em `/cadastro`, o usuário recém-criado passa a ser o ativo.
* **Integridade de dados:** preços, subtotais e totais vêm diretamente da API; saídas com `vagas: 0` ficam desabilitadas e erros `409` de disponibilidade exibem a mensagem retornada pelo back-end.
* **Simulações de escopo acadêmico:** o pagamento é apenas visual (parcelamento em 10x ilustrativo; o pedido já nasce confirmado), o e-mail de confirmação é simulado, o botão "Sair" apenas retorna ao início e os botões de editar/desativar pacote no admin ficam desabilitados por não haver endpoints correspondentes na API.
* **Banco inicial:** o banco de exemplo não contém pedidos; as telas **Minhas viagens** e **Admin · Pedidos** são preenchidas após a primeira compra.

---

## Equipe

* [@beatrizcampos25](https://github.com/beatrizcampos25)
* [@BidiBit](https://github.com/BidiBit)
* [@eduardasslemos](https://github.com/eduardasslemos)
* [@JenniferMorenoNunes](https://github.com/JenniferMorenoNunes)
* [@Rafael-lll](https://github.com/Rafael-lll)
