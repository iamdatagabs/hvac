# HVAC Intelligence — Energy Simulator

Simulador demonstrativo de consumo, eficiência e custo operacional de climatização, criado como case de engenharia de software aplicada à regra de negócio HVAC.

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