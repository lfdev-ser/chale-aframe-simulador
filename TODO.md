# Plano de depuração — Simulador A-frame

- [x] Confirmar o status do dev server e a URL de preview atual.
- [x] Identificar a causa do retorno 404 na página inicial: a URL anterior ficou obsoleta após a restauração do sandbox; a URL atual carrega normalmente.
- [x] Corrigir a rota/servidor/configuração necessária sem quebrar o simulador.
- [x] Atualizar o reset visual dos sliders para que o botão “Nova Simulação” restaure 4,00 × 5,00 × 5,00 m.
- [x] Executar verificação TypeScript e build de produção.
- [x] Validar visualmente a página inicial e o fluxo de reset no preview.
- [x] Atualizar este arquivo com o resultado final.

## Resultado

A página inicial abre no preview atual. O fluxo testado foi: largura 4,00 m → alteração para 5,00 m → clique em “Nova Simulação” → retorno para 4,00 m, com cálculos e gráfico atualizados. O TypeScript e o build de produção concluíram sem erros.
