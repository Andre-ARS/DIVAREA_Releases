<p align="center">
  <img src="assets/divarea_icon.png" alt="DIVAREA" width="128">
</p>

<h1 align="center">DIVAREA 1.9.0</h1>
<p align="center">Divida terrenos em lotes e revise as anotações no AutoCAD.</p>

## Comandos

- **`DIVAREA`** divide uma polilinha fechada em lotes, com opção de estrada interna. Informe a quantidade de lotes ou use **Área-alvo** para calcular quantos cabem. Confira a divisão na prévia antes de criar.
- **`RENUMLOTE`** renumera lotes que já existem no desenho. Você pode organizar a seleção por zonas, escolher o número inicial de cada uma e incluir áreas e comprimentos das divisas.

Nos dois comandos, a prévia de cotas mostra os vértices e os comprimentos dos segmentos. Use **Lados** para ajustar onde cada lado começa e termina antes de confirmar as cotas.

![Demonstração animada do DIVAREA, da seleção do terreno à criação de três lotes com numeração e áreas](assets/divarea-fluxo-de-divisao.gif)

*Demonstração ilustrativa da criação de lotes com o DIVAREA.*

## Instalação

1. Feche o AutoCAD.
2. Na seção **Releases**, baixe e execute **Instalar_DIVAREA.exe**.
3. Reabra o AutoCAD e digite `DIVAREA` ou `RENUMLOTE`.

Use o AutoCAD completo para Windows de 64 bits. A versão de referência é o AutoCAD 2022. Versões posteriores podem carregar o pacote, com validação pendente. A geometria deve estar desenhada em metros.

## Suporte

Use a seção **Issues** para relatar problemas ou sugerir melhorias. Informe a versão da DIVAREA e do AutoCAD.
