# Renda com IA

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Renda com IA](guia/assets/banner-es.jpg)](https://inematds.github.io/renda-com-ia/guia/es/)

## Qué es

Ya conoces problemas, clientes y decisiones que una herramienta por sí sola no entiende. Renda com IA es un kit gratuito para transformar esa experiencia en el diseño de una operación con apoyo de agentes. Ves una posibilidad concreta, distribuyes los roles, preparas una demostración y organizas una oferta. El kit también ayuda a reconocer lo que puede seguir siendo tuyo: método, experiencia, reputación y autonomía. Los documentos funcionan en un editor; un generador local opcional crea tu mapa en una página.

## Descubre la posibilidad

Tu experiencia puede orientar a un equipo de IA para organizar solicitudes, preparar borradores y acompañar una entrega. Tú diriges y revisas. El kit ayuda a pasar de esa visión a un mapa y una oferta; no instala ni ejecuta agentes.

[Guía completa](https://inematds.github.io/renda-com-ia/guia/es/) · [Videos](https://inematds.github.io/renda-com-ia/videos/)

## Empieza por tu visión

Descarga [el kit](renda-com-ia-kit.zip), extráelo y abre kit/COMECE-AQUI.md. Luego usa kit/visao.md, equipe.md, oferta.md y algo-seu.md. Puedes completar los documentos en un editor.

## Cuánto cuesta

La guía y el kit son gratuitos, y el kit no cobra por uso. Completar las fichas y generar el mapa no cuesta nada. Para hacer la demostración con IA, usa la herramienta que ya tienes. Si es de pago, revisa el precio en el sitio oficial.

- **🧠 IA:** Sugiere cómo organizar los roles de tu equipo y prepara borradores con pedidos ficticios. Esto consume el límite del plan de la IA que ya usas.
- **⚙️ Programa, sin IA:** El generador del mapa y el verificador de la planilla se ejecutan en tu computadora con Python 3, sin internet y sin gastar IA. Su uso es opcional.

## Qué incluye el kit

Este kit te ayuda a transformar la experiencia que ya tienes en el diseño de una operación respaldada por IA, con roles definidos, una demostración planificada y un borrador de oferta. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Ficha de la visión (en portugués)](kit/visao.md)**: te ayuda a describir la escena de la entrega que quieres dirigir, con un ejemplo ficticio de mantenimiento.
- **[Mapa del equipo de IA (en portugués)](kit/equipe.md)**: muestra lo que cada rol recibe, entrega y cuándo te llama, e incluye una solicitud lista para tu asistente.
- **[Borrador de oferta (en portugués)](kit/oferta.md)**: organiza para quién es, qué incluye, qué queda fuera y cómo el cliente verifica la entrega.
- **[Ficha de lo que sigue siendo tuyo (en portugués)](kit/algo-seu.md)**: enumera lo que puedes acumular, como método y reputación, qué evidencia guardar y qué respetar.
- **[Plan de 30 días (en portugués)](kit/plano-30-dias.md)**: divide el primer mes en cuatro etapas y dice lo que tendrás en tus manos en cada una.
- **[Generador del mapa en una página](scripts/montar_operacao.py)**: lee la plantilla completada, avisa lo que falta y arma una página con roles, aprobación y oferta. No ejecuta agentes.

**Lo que viene incluido**

- **[Guía de inicio (en portugués)](kit/COMECE-AQUI.md)**: muestra el orden de uso de las fichas y explica cómo generar el mapa en tu computadora.
- **[Operación de ejemplo y plantilla en blanco](kit/operacao-exemplo.json)**: muestra una operación ficticia de mantenimiento ya completada; la plantilla vacía recibe tu caso.
- **[Tabla de seis caminos](kit/caminhos.csv)**: compara seis áreas de trabajo con IA: el cuello de botella, la primera prueba, lo que necesitas tener y el límite.
- **[Guion de conversación y ficha de hipótesis (en portugués)](kit/entrevista.md)**: incluye siete preguntas para quien vive el problema y una ficha para anotar evidencias, dudas y decisión.
- **[Hoja de investigación y verificador](scripts/conferir.py)**: cuenta los campos completados en cada camino y señala los que faltan. No verifica si los datos son verdaderos.
- **[Pruebas de los programas](scripts/testar_operacao.py)**: comprueban si el generador y el verificador aceptan los ejemplos y rechazan datos incompletos o incorrectos.

## Generador local opcional

Con Python 3, dentro de la carpeta extraída:

```bash
python3 scripts/montar_operacao.py kit/operacao-exemplo.json --saida exemplo-operacao.md
```

Windows: usa py -3 en lugar de python3. Abre exemplo-operacao.md para ver el mapa listo. Copia kit/operacao-modelo.json como kit/minha-operacao.json y complétalo para tu caso, conservando las claves. Elige un nombre nuevo para el archivo de salida.

El programa organiza el documento; no comprueba el funcionamiento, la demanda ni los ingresos. Los ejemplos son ficticios. [Fuentes y límites](FONTES.md).

## Verificación

```bash
python3 scripts/testar_operacao.py
python3 scripts/testar.py
```

## Comparación de los enfoques

El primer video se conserva: https://www.youtube.com/watch?v=aQoAdOuU_K4 . El segundo está en producción, con la visión de posibilidad y construcción. [Plan de comparación](comparacao/PLANO.md) y [guía A congelada](comparacao/a/guia/). Es una comparación editorial, con fechas y exposición diferentes.

[Nuevo video: tu experiencia puede dirigir un equipo de IA](https://www.youtube.com/watch?v=zOCYbP3yoR8) · [Player](https://inematds.github.io/renda-com-ia/videos/possibilidades/)
