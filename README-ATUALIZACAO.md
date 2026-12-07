# Leonida Garage GTA 6 — versão 2.1

## Novidade: arquivar veículos

- Cada veículo agora pode ser arquivado ou restaurado pelo botão no formulário de edição.
- Veículos arquivados deixam de aparecer nas abas normais e não contam para a capacidade das garagens.
- A aba **Archived** reúne os veículos arquivados.
- Restaurar devolve o veículo à garagem, mantendo nome, status, observações e foto.
- **Delete** continua sendo uma ação separada e permanente, com confirmação.
- O campo `archived` é salvo no mesmo registro IndexedDB; não há migração destrutiva nem alteração no banco local `LeonidaGarageDB`.
- Exportação e importação de backup preservam o estado arquivado porque o registro completo do veículo é exportado/importado.

## Atualização

Substitua no GitHub os arquivos do projeto pelos arquivos desta versão e faça o commit. O cache do Service Worker foi atualizado para `gta6-tracker-v7`.

Não limpe os dados do site, não desinstale o app e não apague o armazenamento do navegador. A atualização não apaga as fotos nem os veículos existentes.
