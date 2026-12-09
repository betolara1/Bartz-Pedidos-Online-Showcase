<div align="center">

# 🛒 Bartz Pedidos Online

### Portal B2B de pedidos dos lojistas, do envio do projeto à entrega na loja

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![AdminLTE](https://img.shields.io/badge/AdminLTE-3C8DBC?style=for-the-badge)
![Java](https://img.shields.io/badge/Integração-Java_+_DB2-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

> 🔒 **Código privado**: sistema em produção da Bartz Móveis Planejados. Este repositório apresenta o projeto e o que eu desenvolvi nele. Posso demonstrar o código em entrevista.

</div>

---

## 🎯 Contexto

A Bartz vende móveis planejados por uma rede de **lojistas**. Cada venda vira um pedido que passa por engenharia, produção, carregamento e entrega. O portal centraliza esse ciclo: o lojista envia o projeto do Promob e acompanha cada etapa, e a fábrica controla situação, datas, pagamentos e cargas.

## 🧑‍💻 Minha atuação

Sou responsável pela **sustentação e evolução** do sistema, que é legado e está em produção:

- **Pedidos de engenharia** e **importação de pedidos por XML** do Promob, com novas tabelas e migrações de banco.
- **Sincronizador de pedidos** rodando em segundo plano no servidor, ligado à [API Pedidos ↔ ERP](https://github.com/betolara1/Bartz-API-Pedidos-ERP-Showcase) (Java/Spring Boot), que leva o cliente de cada pedido do site para o ERP em IBM DB2.
- **API de upload de grupos** autenticada por chave, usada pelas ferramentas internas.
- **Log de situação dos pedidos** com índices de banco para os relatórios de produção.
- Correções, melhorias de desempenho e suporte aos lojistas.

---

## ⚡ Módulos do sistema

| Módulo | O que faz |
|---|---|
| 📝 **Pedidos** | Novo pedido, ambientes e itens, envio de arquivos do Promob e de contrato, pedido por XML, pedidos de engenharia |
| 🔄 **Fluxo de situação** | Avançar e voltar etapas, datas previstas de embarque, histórico de cada mudança |
| 💬 **Comentários** | Conversa entre fábrica e lojista em cada pedido, com situação (aberto/resolvido) |
| 💰 **Financeiro** | Formas de pagamento, lançamento de pagamentos, verificação de quitação, valor do pedido |
| ✅ **Conferência** | Conferência dos volumes antes do embarque |
| 🚚 **Carregamento e entrega** | Entrega por volume e por pedido, comentários de carga, transportadoras |
| 🏪 **Cadastros** | Lojistas, pontos de venda, representantes, clientes, cidades, versões do Promob |
| 👥 **Acesso** | Usuários, perfis e permissões, ativação e bloqueio, troca de senha |
| 📊 **Relatórios** | Pedidos por situação, relatórios de produção e auditoria |
| 🔎 **Acompanhe** | Página para o lojista acompanhar o pedido |

---

## 🏗️ Arquitetura

```mermaid
graph LR
    L["🏪 Lojista<br/>(navegador)"] --> P["Portal PHP<br/>(hospedagem web)"]
    F["🏭 Fábrica<br/>(navegador)"] --> P
    P <--> M[("MySQL<br/>pedidos online")]
    S["⏱️ Sincronizador<br/>(servidor da fábrica)"] --> A["API Pedidos ↔ ERP<br/>Java / Spring Boot"]
    A <--> M
    A <--> D[("IBM DB2<br/>ERP")]
```

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Back-end | PHP · MySQL |
| Front-end | HTML · CSS · JavaScript · jQuery · AdminLTE · Bootstrap |
| PDF | html2pdf / TCPDF |
| Integração | Java 21 · Spring Boot · IBM DB2 · scripts de sincronização |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>
