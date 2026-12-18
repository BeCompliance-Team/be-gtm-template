# be-gtm-template

Template personalizado do Google Tag Manager (GTM) da CMP Be.Aliant, publicado na Galeria de Templates da Comunidade do GTM. No site do cliente, ele grava o estado padrão do Google Consent Mode v2 antes das tags do Google e injeta o script do banner, servido pela CDN da CMP (`https://cdn-api-cmp.becompliance.com/client-side/{company}/{banner}.js`, gerado pelo `api-cmp`). Repositório de apoio: não tem módulo de negócio.

## Comandos
| Para quê | Comando |
|---|---|
| Instalar | N/A — não há dependências nem build |
| Rodar local | N/A — o template roda dentro do GTM; importe o `template.tpl` no editor de templates do GTM |
| Teste de um arquivo | N/A — os cenários ficam na seção `___TESTS___` do `template.tpl` e rodam no editor de templates do GTM |
| Testes relacionados ao diff | N/A — sem runner local; rode os cenários da seção `___TESTS___` no editor do GTM |
| Suíte completa | N/A — sem runner local (cenários na seção TESTS do template.tpl, rodados no GTM) |
| e2e | N/A — o repo não tem |
| e2e nível 1 | N/A — repo fora do modelo modular |
| e2e por módulo | N/A — repo fora do modelo modular |
| CI completo | N/A — o repo não tem CI |
| Lint / build | N/A — sem lint nem build no repo |

Versões: N/A — sem `.tool-versions` nem manifesto; o código é o JavaScript sandboxed do GTM.

## Branches e ambientes
- Principal: `main` — destino de todo PR.
- Ambientes: N/A — sem pipeline no repo. A galeria do GTM publica pelo `metadata.yaml`: cada versão é um `sha` de commit com `changeNotes`, a mais nova no topo (commits `chore: publica ...`).

## QA
| Campo | Valor |
|---|---|
| Alvo | N/A — sem dev1; validação no modo Preview do GTM, como diz o `README.md` (seção 6). [A CONFIRMAR] em qual container de teste |
| Subir local | N/A — template do GTM |
| Derrubar local | N/A — template do GTM |
| URL local | N/A — template do GTM |
| Logs local | N/A — o template escreve no console do Preview do GTM (`logToConsole`) |

## Estrutura
| Pasta | O que tem |
|---|---|
| `template.tpl` | o template inteiro, em seções: `___INFO___`, `___TEMPLATE_PARAMETERS___` (campos da tela), `___SANDBOXED_JS_FOR_WEB_TEMPLATE___` (código), `___WEB_PERMISSIONS___`, `___TESTS___` (cenários) e `___NOTES___` |
| `metadata.yaml` | versões publicadas na galeria (sha + changeNotes), homepage e link da documentação |
| `README.md` | guia de instalação para o cliente (em inglês) |
| `LICENSE` | Apache 2.0 |

Documentação: `README.md`. Repositório de apoio, sem mapa de módulos nem `docs/`.

## Regras do projeto
- O código usa só as APIs sandboxed do GTM, via `require(...)` (`setDefaultConsentState`, `injectScript`, `gtagSet`, `queryPermission`, `logToConsole`, `encodeUriComponent`). API nova pede a permissão correspondente na seção `___WEB_PERMISSIONS___`, senão o GTM bloqueia a tag.
- O Client ID tem o formato `{company}/{banner}`; cada segmento é codificado com `encodeUriComponent` ao montar a URL, e valor fora do formato é rejeitado sem publicar estado de consentimento (`metadata.yaml`, versão `b1571b5`).
- `url_passthrough` e `ads_data_redaction` saem como comandos `set` próprios, antes do `default`: dentro do objeto de consentimento o gtag os descarta (comentário no cenário de teste correspondente).
- Os cenários de `___TESTS___` estão em português; mudança de comportamento ganha cenário novo.

## Pontos de atenção
- Gravar global (`window.*`) quebra a tag: o sandbox do GTM bloqueou a escrita de `__beCmpBootstrap` e parou a tag antes de injetar o script da CMP (`metadata.yaml`, versão mais nova).
- O site de ajuda (`info-cookies`) serve uma cópia deste `template.tpl` em `assets/template.tpl`, para download em `gcm.html`; hoje as duas são idênticas. Mudar um sem o outro faz o cliente baixar uma versão diferente da que está na galeria.
- Publicar é acrescentar a versão no topo do `metadata.yaml` com o sha do commit do template; o sha precisa existir na `main`. [A CONFIRMAR] se a galeria lê só a `main`.

## Dependências
- CDN da CMP (`cdn-api-cmp.becompliance.com/client-side/`): o script do banner injetado pelo template, gerado pelo `api-cmp`.
- Google Tag Manager e Google Consent Mode v2 (APIs sandboxed e Galeria de Templates da Comunidade).
- `info-cookies`: documentação pública (`https://cookies.becompliance.com`, citada no `metadata.yaml`) e cópia do template para download.
