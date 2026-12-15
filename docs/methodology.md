# Metodologia do simulador

O modelo converte carga térmica requerida em potência elétrica estimada por `P_el = Q_frio / COP_efetivo`. O consumo diário é `P_el × horas/dia`; o mensal é `consumo diário × dias/mês`; o custo é `kWh × tarifa`. A conversão aproximada é `EER (BTU/Wh) ≈ COP × 3,412`.

O protótipo aplica ajustes heurísticos ao COP para temperatura externa, setpoint e carga parcial. Esses ajustes são exclusivamente didáticos: não são curvas de fabricante, não representam simulação termodinâmica e não devem embasar dimensionamento ou promessa de economia.

Para uso profissional, substituir as hipóteses por dados certificados do equipamento e condições de ensaio aplicáveis; considerar capacidade disponível, psicrometria, carga térmica, perfil horário, manutenção, demanda e tarifas. O resultado não substitui projeto HVAC ou avaliação por profissional habilitado.