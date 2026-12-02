---
trigger: always_on
---

# Regra de Sincronia e Uso de Endpoints de Request

Esta regra existe para manter o contrato entre o repositório de dados/back (`fitguide-exercises`) e o app front-end (`FitGuide`) sempre alinhado sem desperdiçar contexto.

## 1. Regra de Leitura Condicional (Obrigatória)

- **NÃO leia** o arquivo `docs/padroes_requests.md` em tarefas rotineiras que não envolvam endpoints, links ou schemas consumidos pelo app.
- **Leia TODO o conteúdo** de `docs/padroes_requests.md` **se e somente se** a tarefa atual envolver qualquer uma das ações abaixo:
  - criação, modificação, renomeação, deleção, geração ou uso de links/endpoints em `database/` ou scripts que publicam os JSONs;
  - alteração de padrão de caminho ou idioma (`ptbr`, `en`, `pt.json`, `en.json`, `_pt.json`, `_en.json`, `config_notifications.json`);
  - alteração de nome de arquivo JSON, ID de item de notificação ou campos/parâmetros/placeholders esperados pelo front-end.

## 2. Regra de Atualização e Espelhamento Back ↔ Front

Sempre que houver qualquer modificação, inserção, deleção ou mudança de contrato nos endpoints ou arquivos servidos:
1. Leia primeiro `docs/padroes_requests.md` por completo antes de editar ou gerar arquivos.
2. Atualize `docs/padroes_requests.md` mantendo estritamente o formato em **texto puro (sem formatação Markdown)**.
3. Espelhe exatamente a mesma atualização em `/Volumes/Desenvolvimento_hub/FitGuide/docs/padroes_requests.md` para manter front e back atualizados (caso o repositório do front-end não esteja acessível no ambiente, avise explicitamente o usuário para replicar a alteração).
