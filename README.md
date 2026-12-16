[LEIA-ME_Geely_EX2_Max.md](https://github.com/user-attachments/files/36464759/LEIA-ME_Geely_EX2_Max.md)
# GEELY EX2 MAX — Gestão Inteligente

Arquivo único: `Geely_EX2_Max_Gestao_Inteligente.html`. Dê dois cliques para abrir no Chrome ou Edge (precisa de internet só na primeira abertura para carregar os gráficos e o Excel).

## Como usar
1. Configurações: confira parcela, juros, prazo, custos fixos e cadastre/ajuste os apps.
2. Metas: informe o valor extra para antecipar parcelas e os dias da semana em que trabalha.
3. Todo dia: Fechamento Diário, escolha data e localidade, informe o km do dia e uma linha por app (corridas e valor).
4. Viagens e Fretes: um campo só de rota (ex.: Remanso → Juazeiro).
5. Backup: Configurações, exportar JSON. Excel: botão "Salvar em Excel" (mesmo formato da planilha original + abas AppsDia, DiasDetalhe e Metas).

## Regras
- Meta do mês = parcela + custos do carro + valor extra (ou meta manual). Toda renda do mês entra na mesma meta; renova todo mês.
- Preciso por dia = (meta − já feito) ÷ dias de trabalho restantes.
- Km do dia é contado uma vez; rateio entre apps: inteiro para cada app (padrão), proporcional às corridas, ao bruto ou manual.
- CSV de apps: `data;localidade;aplicativo;corridas;km_dia;bruto;taxas;descontos`.
- Dados ficam no navegador (IndexedDB). Faça backup JSON com frequência.
