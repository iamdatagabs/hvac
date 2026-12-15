# Metodologia do simulador

Este é um protótipo independente de portfólio, sem vínculo institucional, comercial ou endosso de qualquer empresa ou fabricante.

O modelo converte carga térmica requerida em potência elétrica estimada por `P_el = Q_frio / COP_efetivo`. O consumo diário é `P_el × horas/dia`; o mensal é `consumo diário × dias/mês`; o custo é `kWh × tarifa`. A conversão aproximada é `EER (BTU/Wh) ≈ COP × 3,412`.

O protótipo aplica ajustes heurísticos ao COP para temperatura externa, setpoint e carga parcial. Esses ajustes são exclusivamente didáticos: não são curvas de fabricante, não representam simulação termodinâmica e não devem embasar dimensionamento ou promessa de economia.

Para uso profissional, substituir as hipóteses por dados certificados do equipamento e condições de ensaio aplicáveis; considerar capacidade disponível, psicrometria, carga térmica, perfil horário, manutenção, demanda e tarifas. O resultado não substitui projeto HVAC ou avaliação por profissional habilitado.

## Uso em venda consultiva

O simulador deve ser usado como apoio à descoberta e à qualificação da oportunidade, não como mecanismo automático de escolha ou fechamento. O roteiro de perguntas organiza a conversa em torno de quatro dimensões: perfil de operação, problema percebido, critério de decisão e próximo passo de validação. Os valores de entrada precisam ser confirmados com o cliente e, quando aplicável, medidos em campo.

O menor custo operacional estimado não equivale necessariamente à melhor solução. Uma proposta consultiva deve considerar investimento inicial, custo total de propriedade, manutenção, conforto, confiabilidade, flexibilidade, capacidade disponível, suporte e restrições de instalação. Não prometer economia com base apenas neste protótipo.
