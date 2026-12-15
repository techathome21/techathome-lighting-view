# Tech@Home Lighting View

![Tech@Home](assets/logo.png)

**Target release / Release preparada:** `1.0.1`

Vista Quiet Luxury para controlo de iluminação interior ou exterior. Descobre entidades finais através das labels nativas `Iluminação` e `Exterior`, elimina duplicados e agrupa por piso e divisão.

## Funcionalidades / Features

- Toque prolongado (500 ms) no botão individual de uma entidade `light` abre More Info nativo; toque simples desliga. / Long press on an individual light power button opens native More Info; tap turns off. Switch and group controls unchanged.

- Âmbitos `interior` e `exterior`; controlos individual, divisão, piso e global.
- Apenas entidades elegíveis e ligadas entram nos comandos coletivos.
- Entidades desativadas, indisponíveis e duplicadas são excluídas do alvo.
- Editor visual e custom element `techathome-lighting-view` preservados.

## Instalação / Installation

No HACS, adicionar `https://github.com/techathome21/techathome-lighting-view` como repositório personalizado **Dashboard**, instalar uma release e recarregar o frontend. Manualmente, copiar o JS para `/config/www/` e criar um recurso `/local/techathome-lighting-view.js` do tipo `module`.

```yaml
type: custom:techathome-lighting-view
scope: interior
grid_options:
  columns: full
```

Usar `scope: exterior` para a vista exterior. O integrador cria manualmente as vistas e Navigation Paths. Aplicar labels às entidades finais; grupos etiquetados podem incluir membros fora do âmbito e não devem sobrepor-se.

## Pré-requisitos, utilização e troubleshooting / Prerequisites, usage and troubleshooting

Requer Home Assistant com registos nativos acessíveis. Aceitação LAB real reportada pelo integrador em 2026-12-15, incluindo conta não administradora. Se a vista estiver vazia, confirmar labels, estado, `disabled_by`, área/piso e scope. Equipamentos sem área/piso aparecem nos agrupamentos de fallback.

## Upgrade e rollback

Guardar YAML e versão instalada. HACS oferece releases anteriores; numa instalação manual restaurar o JS anterior e limpar cache. A release não cria dashboards automaticamente.

## Limitações conhecidas / Known limitations

Instalação HACS, rollback e matriz de dispositivos validados pelo integrador em 2026-12-15.

Related: [Home Card](https://github.com/techathome21/techathome-home-card), [classic Room Card](https://github.com/techathome21/techathome-room-card), Adaptive Room View and Covers View.

## Licença / License

MIT — ver [LICENSE](LICENSE). SPDX-License-Identifier: `MIT`.
