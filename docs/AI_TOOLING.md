# Eficiência de contexto e execução — piloto AISDD

Data: 30/12/2026. Escopo: desenvolvimento assistido por IA; não altera o produto, dependências de runtime, CI, autenticação ou produção. O projeto funciona sem qualquer destas ferramentas. Estado inicial: integração de instruções e configuração; instalação e benchmark ainda precisam de validação na máquina de desenvolvimento.

## Ordem de uso

1. Retome pelo contexto obrigatório: docs/00_RULES.md, docs/04_NEXT_TASK.md, docs/07_HANDOFF.md e docs/09_INDEX.md. Defina tarefa única, contratos e aceite, confirme branch/SHA e estado do checkout.
2. **Graphify:** se o grafo for atual e útil, faça uma consulta curta por símbolo antes de ampliar a leitura. Confirme as relações no código, no mapa e nos testes. Sem grafo, suporte de linguagem ou resultado confiável, use busca focalizada diretamente.
3. **Ponytail:** aplique o princípio do menor diff completo: procure implementação e dependências existentes; use recursos nativos quando suficientes; não crie abstrações especulativas. Segurança, validação de entradas, acessibilidade, tratamento de falhas, contratos, regressão, documentação e continuidade não podem ser reduzidos para economizar tokens.
4. **RTK:** quando disponível, use explicitamente para comandos de leitura de rotina (por exemplo, `rtk git status`, `rtk git diff --stat`). Para diagnóstico, stack traces, checks, Security Gate e qualquer falha ou saída truncada, use o comando original e o código de saída real. Não repita comandos com efeito colateral para recuperar saída. Nunca coloque tokens, cookies ou dados operacionais nos argumentos.
5. Registre evidências conforme o AISDD. Se o auxílio custar mais contexto ou ocultar fatos, desative-o naquela tarefa.

## Configuração local, sem instalação automática

- Graphify: fonte oficial [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify); pacote PyPI oficial `graphifyy`. Após revisar versão, licença e dependências, instalar versão fixada em ambiente isolado via `uv tool install graphifyy==VERSAO_VERIFICADA`. Confirmar `graphify --version` e ajuda. Não usar pacote homônimo.
- RTK: [rtk-ai/rtk](https://github.com/rtk-ai/rtk); use somente CLI de release verificada (checksum/licença compatível). Confirmar `rtk --version`. Não instalar RTK Proxy, daemon, interceptação de chamadas de modelo ou hooks globais. A integração de Codex deste piloto é explícita, sem reescrita automática.
- Ponytail: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail). Os princípios estão adaptados no AGENTS.md local. Não instalar ou confiar em hooks de terceiros automaticamente. Avalie o plugin/skill oficial separadamente, após revisão de versão, licença e precedência.

### Graphify local e sob demanda

Trabalhe na raiz de um checkout limpo e revisado, somente com arquivos de código autorizados e sem dados de operação. Verifique o escopo e as exclusões de `.graphifyignore` antes de executar. A configuração é defesa adicional, não garantia de privacidade. Não indexe segredos, arquivos desconhecidos, symlinks ou dados pessoais. Se necessário, use checkout descartável apenas com código autorizado. Não utilize APIs/modelos, MCP hospedado, exportação externa, extração semântica ou watchers. Use a CLI após confirmar suporte destas opções na versão instalada:

```sh
graphify extract . --code-only
graphify cluster-only . --no-label
graphify query "simbolo_ou_arquivo" --budget 1200 --depth 2
```

Não é necessário exportar HTML ou abrir o grafo visual. Atualize somente quando o código relevante mudar, em vez de rodar a cada comando/commit. Preserve o grafo e caches localmente fora do versionamento, sem compartilhá-los automaticamente. Confirme o SHA e as alterações locais antes de confiar no grafo. Se a revisão não for conhecida ou o grafo estiver desatualizado, trate a resposta como hipótese.

**Escopo deste projeto:** Trate Router como projeto separado/histórico; não transfira nele regras operacionais atuais do Fluxo. Mapeie código fonte React/TypeScript e server/; exclua bundles api/index.cjs, source maps, cadastros, arquivos de integração real e dados locais.

### Benchmark de adoção

Faça primeiro um piloto manual com dados sintéticos e duas tarefas equivalentes por categoria: localizar dependências, diagnosticar uma falha de teste e fazer uma alteração pequena. Mesmo modelo, revisão, especificação e critérios de aceite; sessões novas, sem agentes paralelos nem serviços residentes, especialmente em máquinas com 8 GB de RAM.

Registre versão das ferramentas, tempo, pico de RAM, tokens de entrada/saída quando observáveis, estimativa de `rtk gain` separada do consumo real do provedor, comandos repetidos, escopo do diff e resultados dos testes. Não confunda economia estimada de saída com cota do Codex. Só ampliar adoção se não houver regressão de qualidade, segurança, custo ou tempo. Na ausência de binários ou métricas, registrar pendência, não estimar ganho.

Reversão: use comandos normais e busca focalizada, deixe de consultar o grafo e remova somente os artefatos locais gerados após conferir que não contêm trabalho do usuário. A política AISDD original permanece.
