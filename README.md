# Cardápio 3D

**Cardápio digital com o prato em 3D e em realidade aumentada, para o cliente ver na mesa, no tamanho real,
antes de pedir.** Produto em marca branca, **instalado de forma independente em cada restaurante**: um servidor por
restaurante, sem mensalidade de plataforma, sem telemetria e sem serviço de terceiros dentro do produto.

> **Este repositório é uma vitrine.** O projeto é proprietário e será comercializado, então o código-fonte
> **não está aqui**. Aqui ficam a visão do produto, capturas de tela, a arquitetura em alto nível, as decisões técnicas
> e os resultados medidos. Licença: todos os direitos reservados (veja [LICENSE](LICENSE)).

## O problema

Foto de prato não mostra o tamanho nem o volume. O cliente pede por impressão, e o restaurante quase não tem como
mostrar a porção real. O Cardápio 3D deixa o cliente girar o prato em 3D e colocá-lo sobre a mesa em realidade aumentada,
em escala 1:1, direto no navegador do celular, sem instalar aplicativo.

## O que o produto faz

| Para o cliente | Para o restaurante |
|---|---|
| Abre o cardápio pelo **QR da mesa**, sem aplicativo | Painel para catálogo, preços, variações e alergênicos |
| Vê o **prato em 3D**, com tela cheia e zoom | **Escaneia o prato pelo celular**; o servidor reconstrói o modelo |
| Coloca o prato **na mesa em RA**, em tamanho real | Revisa a forma, confere as medidas com a régua e publica |
| Filtra por alergênicos declarados, busca, favoritos | Equipe com funções e permissões, por filial |
| Funciona em iPhone e Android | Estatísticas anônimas, backups cifrados e restauração |

## Capturas de tela

Dados fictícios de um restaurante de teste.

| Cardápio do cliente | Produto com tamanho real |
|---|---|
| ![Cardápio](img/18-cardapio.png) | ![Produto](img/19-produto.png) |

| Painel: produtos | Alergênicos declarados |
|---|---|
| ![Produtos](img/07-produtos.png) | ![Alergênicos](img/08-produto-alergenicos.png) |

| Scanner: marcador de escala | Scanner: escolha do método |
|---|---|
| ![Marcador](img/09-scanner-marcador.png) | ![Método](img/09-scanner-escolha.png) |

| Revisão do modelo 3D | QR por filial e mesa |
|---|---|
| ![Revisão](img/10-revisao-modelo.png) | ![Acessos](img/11-acessos.png) |

| Estatísticas anônimas | Tema da marca |
|---|---|
| ![Estatísticas](img/12-estatisticas.png) | ![Aparência](img/13-aparencia.png) |

| Equipe e permissões | Backups |
|---|---|
| ![Equipe](img/14-equipe.png) | ![Backups](img/16-backups.png) |

## Princípios do projeto

- **Instalação independente.** Cada restaurante tem o seu servidor e os seus dados. Não existe servidor central.
- **Sem terceiros no produto.** Nenhuma chamada a CDN, analytics ou serviço externo; uma política de segurança de
  conteúdo estrita vigia isso nos testes.
- **Privacidade.** Eventos anônimos, sem IP, sem cookie de rastreio e com prazo de retenção.
- **Honestidade com o cliente.** Alergênicos só aparecem se o restaurante declarar e confirmar; o sistema nunca os
  infere. O 3D nunca inventa partes do prato que a câmera não viu (sem IA generativa).
- **Só se diz que funciona o que foi provado**, com teste, medição ou aparelho real.

## Estado do projeto

Atualizado em 2026-12-24. Fonte: lista de aceite do próprio projeto (91 requisitos).

- **74 de 91 requisitos verificados**; os demais dependem de uma captura real de prato, de outro aparelho Android ou de
  um domínio próprio.
- **601 testes unitários e 131 testes ponta a ponta** passando; as dependências de produção sem vulnerabilidade conhecida.
- **Realidade aumentada conferida em aparelhos reais:** iPhone (AR Quick Look, tamanho real) e Android Samsung A16
  (RA própria em WebXR com os botões *Reposicionar* e *Tamanho real*).
- **Ainda não provado:** a reconstrução 3D de um prato **real** de ponta a ponta (a primeira captura real é a próxima etapa;
  o fluxo foi provado com capturas sintéticas), o Scene Viewer do Google em um segundo Android e a medida de interatividade (INP)
  em aparelho real.

Veja a [arquitetura](docs/ARQUITETURA.md) e as [decisões e resultados medidos](docs/DECISOES_E_RESULTADOS.md).

## Como experimentar

Como o código não é aberto, não há o que baixar e rodar. A demonstração acontece de duas formas:

1. **Pelas capturas de tela acima** e pelos documentos deste repositório.
2. **Ao vivo, sob agendamento**: uma demonstração com a RA no celular, para professores, avaliadores e possíveis
   parceiros. Entre em contato pelo [perfil do GitHub](https://github.com/GabrielSantos1804).

## Contato

Gabriel da Silva Santos, [@GabrielSantos1804](https://github.com/GabrielSantos1804).
