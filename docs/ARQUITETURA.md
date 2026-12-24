# Arquitetura (visão geral)

Resumo em alto nível. Não inclui código nem detalhes internos de implementação.

## Uma instalação por restaurante

```mermaid
flowchart LR
  subgraph Cliente["Celular do cliente"]
    Nav["Navegador"]
    RA["RA: Quick Look (iPhone) / WebXR (Android)"]
  end
  subgraph Admin["Celular ou computador do restaurante"]
    Painel["Painel e scanner"]
  end
  subgraph Instalacao["Servidor do restaurante (Docker Compose)"]
    Proxy["Proxy HTTPS"]
    Web["Aplicação web: cardápio, painel e API"]
    Worker["Worker: tarefas em segundo plano"]
    Recon["Oficina 3D: fotogrametria isolada"]
    BD[("Banco de dados")]
    Arq[("Arquivos: modelos, fotos, backups")]
  end
  Nav --> Proxy --> Web
  RA --> Proxy
  Painel --> Proxy
  Web --> BD
  Web --> Arq
  Worker --> BD
  Worker --> Arq
  Worker --> Recon
```

- O **proxy** é a porta de entrada, com HTTPS e cabeçalhos de segurança.
- A **aplicação web** serve o cardápio público, o painel e a API.
- O **worker** faz o que demora: analisar fotos, reconstruir o modelo, agendar backups.
- A **oficina 3D** roda isolada, **sem acesso à rede**, e só enxerga a pasta de trabalho da captura.
- Opcionalmente, os backups cifrados vão para um bucket de armazenamento **do próprio restaurante**.

## Do prato real ao 3D publicado

```mermaid
flowchart TD
  A["Captura guiada pelo celular (fotos ou vídeo)"] --> B["Envio em partes, com retomada"]
  B --> C["Análise: nitidez, exposição, cobertura e marcador"]
  C -->|insuficiente| A
  C --> D["Reconstrução 3D no servidor do restaurante"]
  D --> E["Escala pelo marcador impresso e limpeza da mesa"]
  E --> F["Revisão no painel: forma, medidas e escala"]
  F -->|rejeitar| A
  F --> G["Arquivos para web, RA do iPhone e RA do Android"]
  G --> H["Validação e publicação no cardápio"]
```

O sistema **não inventa** partes que a câmera não viu: a base do prato, que nunca aparece, fica registrada como
região não capturada.

## Realidade aumentada

- **iPhone:** AR Quick Look, com o prato em tamanho real.
- **Android:** RA própria no navegador (WebXR) com **Reposicionar** e **Tamanho real**; o visualizador do Google fica como alternativa.
- **Sem RA:** visualizador 3D no navegador. **Sem WebGL:** a foto do prato.

## Segurança e privacidade

- Autorização sempre no servidor, em um único ponto, e registro de auditoria das ações administrativas.
- Senhas com hash forte, sessões no banco e cookies protegidos.
- Política de segurança de conteúdo estrita: o produto não carrega nada de terceiros.
- Eventos de uso anônimos, sem IP, com prazo de retenção e agregação diária.
- Backups cifrados, com restauração testada em um banco vazio.
