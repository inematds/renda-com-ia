# Renda com IA

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Renda com IA](guia/assets/banner.jpg)](https://inematds.github.io/renda-com-ia/guia/)

## O que é

Você já conhece problemas, clientes e decisões que uma ferramenta sozinha não entende. Renda com IA é um kit gratuito para transformar essa experiência no desenho de uma operação apoiada por agentes. Você vê uma possibilidade concreta, distribui os papéis, prepara uma demonstração e organiza uma oferta. O kit também ajuda a reconhecer o que pode continuar seu: método, repertório, reputação e autonomia. Os documentos funcionam em um editor; um gerador local opcional monta seu mapa em uma página.

## Veja a possibilidade

Sua experiência pode orientar uma equipe de IA para organizar pedidos, preparar rascunhos e acompanhar uma entrega. Você dirige e revisa. O kit ajuda a passar dessa visão a um mapa e a uma oferta; não instala nem executa agentes.

[Guia completo](https://inematds.github.io/renda-com-ia/guia/) · [Vídeos](https://inematds.github.io/renda-com-ia/videos/)

## Comece pela sua visão

Baixe [o kit](renda-com-ia-kit.zip), extraia e abra kit/COMECE-AQUI.md. Depois use kit/visao.md, equipe.md, oferta.md e algo-seu.md. Você pode preencher os documentos num editor.

## Quanto custa

O guia e o kit são gratuitos, e o kit não faz cobrança por uso. Preencher as fichas e gerar o mapa não custa nada. Para fazer a demonstração com IA, use a ferramenta que você já tem. Se ela for paga, confira o preço no site oficial.

- **🧠 IA:** Sugere como organizar os papéis da sua equipe e prepara rascunhos com pedidos fictícios. Isso gasta o limite do plano da IA que você já usa.
- **⚙️ Programa, sem IA:** O gerador do mapa e o conferidor da planilha rodam no seu computador com Python 3, sem internet e sem gastar IA. O uso deles é opcional.

## O que vem no kit

Este kit serve para transformar a experiência que você já tem no desenho de uma operação apoiada por IA, com papéis definidos, uma demonstração planejada e um rascunho de oferta. Para isso, você recebe:

**As peças principais**

- **[Ficha da visão](kit/visao.md)**: ajuda você a descrever a cena da entrega que quer conduzir, com um exemplo fictício de manutenção.
- **[Mapa da equipe de IA](kit/equipe.md)**: mostra o que cada papel recebe, entrega e quando chama você, e traz um pedido pronto para o seu assistente.
- **[Rascunho de oferta](kit/oferta.md)**: organiza para quem é, o que entra, o que fica fora e como o cliente confere a entrega.
- **[Ficha do que fica seu](kit/algo-seu.md)**: lista o que você pode acumular, como método e reputação, que evidência guardar e o que respeitar.
- **[Plano de 30 dias](kit/plano-30-dias.md)**: divide o primeiro mês em quatro etapas e diz o que você terá em mãos em cada uma.
- **[Gerador do mapa em uma página](scripts/montar_operacao.py)**: lê o modelo preenchido, avisa o que falta e monta uma página com papéis, aprovação e oferta. Não executa agentes.

**O que vem junto**

- **[Guia de início](kit/COMECE-AQUI.md)**: mostra a ordem de uso das fichas e explica como gerar o mapa no computador.
- **[Operação de exemplo e modelo em branco](kit/operacao-exemplo.json)**: mostra uma operação fictícia de manutenção já preenchida; o modelo vazio recebe o seu caso.
- **[Tabela de seis caminhos](kit/caminhos.csv)**: compara seis áreas de trabalho com IA: o gargalo, a primeira prova, o que você precisa ter e o limite.
- **[Roteiro de conversa e ficha de hipótese](kit/entrevista.md)**: traz sete perguntas para quem vive o problema e uma ficha para anotar evidências, dúvidas e decisão.
- **[Planilha de investigação e conferidor](scripts/conferir.py)**: conta os campos preenchidos em cada caminho e aponta os que faltam. Não verifica se os dados são verdadeiros.
- **[Testes dos programas](scripts/testar_operacao.py)**: conferem se o gerador e o conferidor aceitam os exemplos e recusam dados incompletos ou errados.

## Gerador local opcional

Com Python 3, dentro da pasta extraída:

```bash
python3 scripts/montar_operacao.py kit/operacao-exemplo.json --saida exemplo-operacao.md
```

Windows: py -3 no lugar de python3. Abra exemplo-operacao.md para ver o mapa pronto. Copie kit/operacao-modelo.json como kit/minha-operacao.json e preencha para seu caso, preservando as chaves. Escolha um nome de saída novo.

O programa organiza o documento; não comprova funcionamento, demanda ou renda. Exemplos são fictícios. [Fontes e limites](FONTES.md).

## Verificação

```bash
python3 scripts/testar_operacao.py
python3 scripts/testar.py
```

## Comparação das abordagens

O primeiro vídeo está preservado: https://www.youtube.com/watch?v=aQoAdOuU_K4 . O segundo está em produção com a visão de possibilidade e construção. [Plano de comparação](comparacao/PLANO.md) e [guia A congelado](comparacao/a/guia/). É comparação editorial, com datas e exposição diferentes.

[Novo vídeo: sua experiência pode dirigir uma equipe de IA](https://www.youtube.com/watch?v=zOCYbP3yoR8) · [Player](https://inematds.github.io/renda-com-ia/videos/possibilidades/)
