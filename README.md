# Victor Cabral

**AI Engineer · Enterprise AI · AI Agents · Intelligent Automation**

Comecei construindo sites e hoje trabalho com IA aplicada a operações enterprise na Accenture. Na Piligrin e na V2G, junto engenharia, dados, marketing e vendas. Meu ponto de partida é entender onde o trabalho trava e construir algo que a gente consiga testar de ponta a ponta.

**[Testar o Jev no navegador](https://victorcabralnsilva.github.io/applied-ai-portfolio/)** · Compare a seleção por regras e por IA em três briefings fictícios.

## Engenharia na prática

- **Jev — avaliação de referências.** Um classificador offline e um adaptador de LLM usam o mesmo formato de saída. O código valida os IDs e mantém título e URL ligados ao catálogo original. O SQLite reaproveita buscas equivalentes. Orientei o piloto original e seus critérios de avaliação. [Código](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/demos/jev.py)
- **Onboarding — consistência de dados.** O lote e a solicitação são gravados na mesma transação. A repetição reaproveita os códigos, um conflito reverte o lote e a reserva fica vinculada à agência e ao anunciante certos. Defini a jornada e validei o fluxo em QA. [Código](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/demos/onboarding.py)
- **Relatório de mídia e triagem de solicitações.** O relatório preserva a origem das métricas e só calcula o custo por lead quando os dados permitem. A triagem encaminha pedidos incompletos ou duplicatas prováveis para revisão humana. [Relatório](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/demos/media_reporting.py) · [Triagem](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/demos/request_triage.py)
- **Eventos de pagamento.** Um webhook fictício valida assinatura HMAC, registra eventos de forma idempotente e mantém o estado mesmo com entregas fora de ordem. [Código e testes](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/integracoes.md#eventos-de-pagamento)
- **Conciliação de leads e vendas.** Identificadores explícitos ligam clique, lead e venda confirmada no escopo do anunciante. Casos ambíguos ficam sem atribuição. [Código e testes](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/integracoes.md#conciliação-de-leads-e-vendas)
- **Motor de decisões de mídia.** Guia para reproduzir o projeto público da equipe V2G, com métricas fictícias, recomendações estruturadas e crédito ao autor. [Guia](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/motor-de-midia.md)

**Como conferir.** O portfólio tem seis demos em Python com dados fictícios, exemplos de falha reproduzíveis e testes automatizados. [Decisões técnicas](https://github.com/VictorCabralNSilva/applied-ai-portfolio/blob/main/arquitetura.md) · [Testes](https://github.com/VictorCabralNSilva/applied-ai-portfolio/tree/main/tests)

## In English

I’m an AI engineer at Accenture and a co-founder of V2G. I build agents, integrations, and workflows for business operations. My public demos show how I approach structured model outputs, retry-safe workflows, data provenance, and human review. [Explore the portfolio](https://github.com/VictorCabralNSilva/applied-ai-portfolio)

Gostou de algum projeto? Vamos conversar. [LinkedIn](https://www.linkedin.com/in/victor-cabral-nascimento-silva/)
