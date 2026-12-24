# Renda com IA

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Renda com IA](guia/assets/banner-en.jpg)](https://inematds.github.io/renda-com-ia/guia/en/)

## What It Is

You already know problems, customers, and decisions that a tool alone cannot understand. Renda com IA is a free kit for turning that experience into the design of an operation supported by agents. You see a concrete opportunity, assign roles, prepare a demonstration, and organize an offer. The kit also helps you recognize what can remain yours: methods, expertise, reputation, and autonomy. The documents work in an editor; an optional local generator builds your map on a page.

## See the Opportunity

Your experience can guide an AI team in organizing requests, preparing drafts, and tracking a delivery. You direct and review. The kit helps you move from that vision to a map and an offer; it does not install or run agents.

[Complete guide](https://inematds.github.io/renda-com-ia/guia/en/) · [Videos](https://inematds.github.io/renda-com-ia/videos/)

## Start with Your Vision

Download [the kit](renda-com-ia-kit.zip), extract it, and open kit/COMECE-AQUI.md. Then use kit/visao.md, equipe.md, oferta.md, and algo-seu.md. You can fill in the documents in an editor.

## How much it costs

The guide and the kit are free, and the kit doesn't charge for usage. Filling out the worksheets and generating the map costs nothing. To run the demonstration with AI, use the tool you already have. If it's a paid tool, check the price on the official website.

- **🧠 AI:** Suggests how to organize your team's roles and prepares drafts with fictional requests. This uses up the limit of the AI plan you already use.
- **⚙️ Software, no AI:** The map generator and the spreadsheet checker run on your computer with Python 3, with no internet and without using any AI. Using them is optional.

## What’s in the kit

This kit helps you turn the experience you already have into a design for an operation supported by AI, with defined roles, a planned demonstration, and a draft offer. Here’s what you get:

**The main pieces**

- **[Vision worksheet (in Portuguese)](kit/visao.md)**: helps you describe the delivery scene you want to lead, with a fictional maintenance example.
- **[AI team map (in Portuguese)](kit/equipe.md)**: shows what each role receives, what it delivers, and when it calls you, and includes a ready-made request for your assistant.
- **[Draft offer (in Portuguese)](kit/oferta.md)**: organizes who it's for, what's included, what's left out, and how the client checks the delivery.
- **[What remains yours worksheet (in Portuguese)](kit/algo-seu.md)**: lists what you can build up, such as methods and reputation, what evidence to keep, and what to respect.
- **[30-day plan (in Portuguese)](kit/plano-30-dias.md)**: divides the first month into four stages and tells you what you'll have in hand at each one.
- **[One-page map generator](scripts/montar_operacao.py)**: reads the completed template, flags what's missing, and builds a page with roles, approval, and offer. It doesn't run agents.

**What comes with it**

- **[Getting started guide (in Portuguese)](kit/COMECE-AQUI.md)**: shows the order in which to use the worksheets and explains how to generate the map on your computer.
- **[Example operation and blank template](kit/operacao-exemplo.json)**: shows a fictional maintenance operation already filled in; the blank template is for your own case.
- **[Table of six paths](kit/caminhos.csv)**: compares six areas of work with AI: the bottleneck, the first proof, what you need to have, and the limit.
- **[Conversation script and hypothesis worksheet (in Portuguese)](kit/entrevista.md)**: provides seven questions for people who live with the problem and a worksheet for noting evidence, doubts, and your decision.
- **[Research spreadsheet and checker](scripts/conferir.py)**: counts the completed fields in each path and points out the missing ones. It doesn't verify whether the data is true.
- **[Program tests](scripts/testar_operacao.py)**: check whether the generator and the checker accept the examples and reject incomplete or incorrect data.

## Optional Local Generator

With Python 3, from inside the extracted folder:

```bash
python3 scripts/montar_operacao.py kit/operacao-exemplo.json --saida exemplo-operacao.md
```

Windows: use py -3 instead of python3. Open exemplo-operacao.md to see the completed map. Copy kit/operacao-modelo.json as kit/minha-operacao.json and fill it in for your case, preserving the keys. Choose a new output name.

The program organizes the document; it does not prove functionality, demand, or income. Examples are fictional. [Sources and limitations](FONTES.md).

## Verification

```bash
python3 scripts/testar_operacao.py
python3 scripts/testar.py
```

## Comparing the Approaches

The first video is preserved: https://www.youtube.com/watch?v=aQoAdOuU_K4 . The second is in production with the vision of possibility and building. [Comparison plan](comparacao/PLANO.md) and [frozen guide A](comparacao/a/guia/). This is an editorial comparison, with different dates and exposure.

[New video: your experience can lead an AI team](https://www.youtube.com/watch?v=zOCYbP3yoR8) · [Player](https://inematds.github.io/renda-com-ia/videos/possibilidades/)
