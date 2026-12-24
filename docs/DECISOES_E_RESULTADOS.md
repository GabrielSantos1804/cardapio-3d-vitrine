# Decisões técnicas e resultados medidos

Cada decisão tem o motivo. Os resultados citam como foram obtidos. Dados de 2026-12-24.

## Decisões

| Decisão | Motivo |
|---|---|
| **Uma instalação por restaurante**, sem servidor central | Os dados do restaurante ficam com ele; sem mensalidade de plataforma e sem ponto único de falha ou de vazamento. |
| **Nenhum serviço de terceiros no produto** (sem CDN, analytics ou fontes externas), vigiado por política de segurança de conteúdo nos testes | Privacidade e independência. Qualquer violação reprova os testes ponta a ponta. |
| **Reconstrução 3D local**, em contêiner sem rede | Fotos e modelos não saem do servidor. O motor externo foi adiado de propósito. |
| **Escala pelo marcador impresso** (quadrados de referência de aresta conhecida) | O tamanho real é o ponto central do produto; o erro de ajuste é mostrado ao restaurante, que ainda confere com uma régua. |
| **Arquivo de RA sem compressão**, arquivo web comprimido | Os visualizadores de RA do celular aceitam melhor o formato simples; o visualizador do navegador usa compressão para carregar rápido. |
| **Tamanho real travado no iPhone**; **Reposicionar** e **Tamanho real** na RA própria do Android | No iPhone a pinça foi desligada para o prato ficar sempre no tamanho real. Na RA própria, o cliente pode ampliar e voltar a 1:1 com um botão. |
| **Alergênicos nunca inferidos** | Só o que o restaurante declara e confirma aparece. Risco de saúde. |
| **Sem IA generativa** na reconstrução | O 3D mostra só o que a câmera viu; a base fica como região não capturada. |
| **Analytics anônimo**, sem IP e com retenção | Estatísticas úteis sem rastrear pessoas. |

## Um achado de aparelho real

No Samsung A16 (sem sensor de profundidade), em uma de quatro sessões de RA o prato apareceu bem menor: o ARCore errou a
escala do mundo, e o botão *Tamanho real* só devolveu o tamanho já errado. A correção foi exigir que o celular se desloque
cerca de 25 cm antes de liberar o toque para colocar o prato. Depois disso, o tamanho ficou certo em todas as tentativas
testadas. É uma amostra pequena; a medida com régua e mais repetições seguem como verificação final.

## Resultados medidos

| O que | Resultado | Como foi medido |
|---|---|---|
| Carregamento do cardápio e do produto | LCP 1,08 s e 0,88 s; deslocamento de layout (CLS) até 0,001 | Laboratório, 4G lento e CPU 4× mais lenta |
| Acessibilidade das telas | Sem problema crítico ou sério (WCAG 2.2 A/AA) | Verificação automática nos testes ponta a ponta |
| Testes | 601 unitários e 131 ponta a ponta, todos passando | Suítes do projeto |
| Dependências de produção | Zero vulnerabilidades conhecidas na última verificação | Auditoria do gerenciador de pacotes |
| Reconstrução 3D | Captura **sintética** de 48 fotos concluída em 825 s, pela fila, com o modelo entrando em revisão | Banco, worker e contêiner de verdade. **Captura de prato real ainda pendente** |
| Backup | Envio de 20 MB em partes a um bucket real (Cloudflare R2) em 16 s, leitura idêntica e exclusão conferida | Teste automatizado contra o bucket real |
| Restauração | Banco vazio e pasta nova, após conferir cifra e integridade | Teste de recuperação em ambiente descartável |
| QR da mesa | Lido pela câmera padrão de um iPhone e de um Android; a chegada é registrada com a origem e a mesa | Aparelhos reais, QR na tela |
| RA | iPhone (Quick Look) e Android (WebXR) abrem, colocam e mantêm o tamanho real | Aparelhos reais |

## O que ainda não está provado

- Reconstrução de um prato real, de ponta a ponta, pelo celular.
- Visualizador de RA do Google (Scene Viewer) em um segundo aparelho Android.
- Medida de interatividade (INP) em aparelho real e comparação do enquadramento com a foto de um prato real.
- Instalação com domínio e certificado próprios do restaurante.
