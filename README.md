# Compliance Pro — SANDBOX / DEMONSTRAÇÃO

> **Estado honesto (2026-12-15): não é screening de compliance em produção.**
> O motor atual consulta apenas 2 registros fictícios de demonstração
> (`REGISTROS_SANCIONADOS_MOCK`) e responde `ambiente: SANDBOX_DEMO`.
> Documento fora da base demo retorna `NAO_CONSTA_NA_BASE_DEMO` — isso
> **não** significa que a pessoa/empresa esteja limpa em OFAC, ONU, UE,
> CEIS/CNEP (CGU), PEP (COAF/BACEN), MTE ou IBAMA.

## O que existe hoje

- `GET /health` — estado do serviço e rotas.
- `GET /api/compliance/listas` — catálogo das 8 listas que uma versão real
  precisaria sincronizar (só o catálogo, sem os dados das listas).
- `GET|POST /api/compliance/auditar` — demonstração com os 2 registros mock.

Sem chave obrigatória; cota gratuita por IP; métodos de escrita recusados (405).
Não envie CPF/CNPJ real esperando uma decisão de compliance: não há feed
oficial sincronizado neste repositório.

## Para virar produção (decisão do dono)

1. Baixar e atualizar os feeds oficiais (CGU Portal da Transparência
   CEIS/CNEP/CEPIM, OFAC SDN, ONU, UE, PEP, MTE, IBAMA) numa rotina própria.
2. Indexar por documento e nome com data/fonte de cada lista na resposta.
3. Revisão LGPD/jurídica do screening antes de expor publicamente.

## Licença

MIT — ver `LICENSE` (licença já declarada em `package.json`).
