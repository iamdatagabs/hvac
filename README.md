# HVAC Intelligence — Energy Simulator

Simulador demonstrativo de consumo, eficiência e custo operacional de climatização, criado como case independente de engenharia de software aplicada à regra de negócio HVAC. Não é um produto oficial, não foi desenvolvido sob encomenda para uma empresa específica e não possui vínculo ou endosso de fabricantes ou prestadores de serviços.

## GitHub Pages
Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main` e pasta `/(root)`. URL esperada: https://iamdatagabs.github.io/hvac/

## Funcionalidades
- Split Inverter, HVAC Rooftop e VRF/VRV.
- Controles para carga térmica, horas/dia, dias/mês, temperatura externa, setpoint, tarifa e COP.
- Consumo, custo, potência elétrica e COP ajustado em tempo real.
- Comparativo tecnológico, gráficos Chart.js e visualizador conceitual Three.js.
- Impressão/exportação em PDF pelo navegador.

## Modelo matemático
`P_el = Q_frio / COP_efetivo`; `E_dia = P_el × horas`; `E_mes = E_dia × dias`; `C_mes = E_mes × tarifa`; `EER ≈ COP × 3,412`.

O ajuste de COP para clima e carga parcial é heurístico e didático, não uma curva certificada de fabricante. Os valores padrão são ilustrativos. Este simulador não substitui cálculo de carga térmica, seleção por catálogo, projeto HVAC, avaliação psicrométrica, medição em campo ou normas técnicas. Para aplicação real, utilizar dados certificados do fabricante e validação profissional.

Stack: HTML, CSS, JavaScript ES Modules, Three.js e Chart.js.

## Aplicação à venda consultiva

O painel inclui um roteiro de descoberta configurável por perfil de operação, dor relatada e critério de decisão. Ele sugere perguntas para qualificar a necessidade antes de apresentar uma tecnologia. A comparação destaca custo operacional estimado, mas não declara automaticamente qual solução deve ser vendida: a recomendação depende também de investimento inicial, manutenção, conforto, confiabilidade, flexibilidade, capacidade disponível e validação técnica.

### Como demonstrar em uma conversa comercial
1. Comece pelo perfil do cliente e pela dor relatada.
2. Faça perguntas sobre ambiente, ocupação, horários, histórico de consumo e manutenção.
3. Ajuste as premissas com dados fornecidos pelo cliente — sem apresentar hipóteses como medições.
4. Compare alternativas e explique os compromissos entre custo, conforto, confiabilidade e expansão.
5. Combine uma visita/levantamento técnico e a validação com catálogo e profissional habilitado.

O simulador é um apoio didático à conversa e não substitui diagnóstico em campo ou proposta técnica-comercial.
