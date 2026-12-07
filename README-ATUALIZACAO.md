# Leonida Garage — atualização da base de veículos

## Arquivos para atualizar no GitHub

Substitua `index.html` e `sw.js` pelos arquivos desta versão e adicione `gta6-vehicles-crossref-db-v3.json` na raiz do repositório (mesma pasta do `index.html`). Também substitua `sw.js` para atualizar o cache do PWA e fazer o navegador carregar o JSON v3. `manifest.json` e `icon-512.svg` permanecem iguais.

## Conteúdo desta versão

A base v3 contém 370 registros: 352 classificados como carros e 18 como motos. Ela é uma ampliação/limpeza da base enviada, não uma declaração de catálogo 100% completo.

## O que mudou

- Base separada em `car` e `motorcycle`.
- Remoção de embarcações, aeronaves, helicópteros, tanques e veículos claramente industriais/de serviço.
- Campo `aliases` para reconhecer nomes alternativos e variações de ano.
- Correspondência exata priorizada; correspondências parciais ambíguas deixam de selecionar arbitrariamente o primeiro resultado.
- Fotos continuam sendo adicionadas manualmente no app. Nenhuma foto é baixada, substituída ou associada automaticamente.
- Os veículos já salvos no navegador permanecem no IndexedDB `LeonidaGarageDB`; a atualização não apaga esse banco.

## Publicação

1. Faça backup/exportação dos veículos no app antes de atualizar, por segurança.
2. No GitHub, substitua `index.html` e `sw.js`.
3. Envie `gta6-vehicles-crossref-db-v3.json` para a raiz do repositório.
4. Faça commit das alterações.
5. Abra o site e atualize com `Ctrl + F5` para evitar cache antigo do PWA.
6. Confira no rodapé/área About o total de registros carregados.

## Limites da base

O catálogo público do MeowDB informa 420 entradas no momento da consulta, incluindo carros, motos, barcos, aeronaves e especiais. Esta atualização filtra e enriquece os registros da base fornecida e acrescenta algumas entradas nomeadas que aparecem no catálogo, mas não afirma cobrir todas as 420 entradas nem que todas as variantes podem ser guardadas. Nomes sem contraparte real confiável ficam com `realName` vazio em vez de receber uma identificação inventada.

As inspirações reais são referências comunitárias e podem ser aproximadas; não são necessariamente confirmações oficiais da Rockstar.


### Correção do Sultan (v1.7.1)

A busca exata por “Sultan” agora aponta para Emperor Sultan, com referência real Lexus IS / Mitsubishi Lancer Evolution VI / Subaru Impreza. A antiga entrada “Karin Sultan” foi mantida apenas como rótulo pré-lançamento e não disputa mais o alias “Sultan”.


### Correção adicional — Sultan (v1.8)

O nome exato `Sultan` agora aponta sem ambiguidade para `Emperor Sultan`. A referência real foi ajustada para Lexus IS, Mitsubishi Lancer Evolution VI e Subaru Impreza WRX. A antiga entrada pré-lançamento `Karin Sultan` foi distinguida para não competir pelo mesmo apelido. O cache do service worker foi atualizado para forçar a versão nova.


## Correções da versão 1.9

- Corrigido o caso `Sultan`: a versão antiga `gta6-vehicles-crossref-db-v2.json` tinha dois registros com o mesmo apelido `Sultan`. O carregador agora nunca recorre ao banco v2 e mantém o banco v3 incorporado ao HTML como fallback.
- O apelido simples `Sultan` aponta explicitamente para `Emperor Sultan`; `Moses' Sultan` continua sendo uma variante separada.
- Confirmado no GTABase o endereço direto do Emperor Sultan: `https://www.gtabase.com/pt/gta-6/veiculos/sultan`. Também incluído o endereço direto de Moses' Sultan. Para os demais veículos sem URL individual confirmada, o app abre o catálogo em vez de inventar um endereço.
- Novo ícone PNG de 512×512 e cache PWA renovado (`gta6-tracker-v5`).
- O banco local de fotos e veículos (`LeonidaGarageDB`) não foi alterado.

**Arquivos desta versão:** `index.html`, `gta6-vehicles-crossref-db-v3.json`, `manifest.json`, `sw.js` e `icon-512.png`. Remova/ignore o ícone antigo `icon-512.svg`; não é mais referenciado pelo manifesto nem pelo cache.


## Correção da instalação no Android (v2.0)

- Manifesto PWA com `id` estável, `display: standalone` e `display_override`.
- Ícones PNG separados nos tamanhos 192×192 e 512×512, além de ícone maskable dedicado para Android.
- Ícone Apple touch atualizado para PNG.
- Cache do service worker atualizado para `gta6-tracker-v6`, incluindo todos os ícones.
- Registro do service worker solicita atualização para evitar manter o script antigo em cache.

**Importante:** no Android, escolha `Instalar app` no menu do Chrome. `Criar atalho` / `Adicionar à tela inicial` cria apenas um atalho de site e pode abrir dentro de uma aba do Chrome; isso não pode ser convertido em janela standalone apenas por código. Após instalar, o PWA deve aparecer na lista de aplicativos do Android e abrir sem a barra/abas do Chrome.
