# Trilha Arduino

Trilha de estudo para retomar Arduino e sistemas embarcados, atualizada até out/2026: o que mudou desde 2021, o que aprender primeiro e a ordem dos módulos.

A página principal (`index.html`) reúne:

- mudanças do ecossistema (placas, IDE e CLI, cores, PlatformIO), cada dado com seu grau de confirmação;
- versões confirmadas em páginas de release, com data;
- comparativo 2021 × 2026;
- recomendações (aprender primeiro, pode esperar, só com projeto);
- roadmap de 10 módulos, com marcação de progresso salva no navegador;
- material do estudo (inventário e aulas dos módulos), com links para os arquivos;
- fontes.

## Ver online

Publicado com GitHub Pages: <https://gilbertometzker.github.io/trilha-arduino/>

## Estrutura

```
index.html           página de orientação
estilo.css           estilo compartilhado por todas as páginas
inventario.html      inventário e plano (página)
inventario.md        o mesmo conteúdo em Markdown (fonte)
modulos/             aulas e experimentos de cada módulo
  modulo-01.html     página do módulo
  modulo-01.md       fonte em Markdown
README.md            este arquivo
```

Pastas previstas, ainda não criadas:

```
sketches/       código dos experimentos e projetos
diagramas/      esquemas, fluxogramas, capturas de bancada
notas/          anotações e medições
```

## Convenções

- Dados de versão e data vêm de fontes primárias (páginas de release). O que vem de fonte secundária ou não foi verificado está marcado como tal.
- A coluna 2021 do comparativo é de memória e não foi verificada.
- Node-RED, Home Assistant, MQTT, TinyML, testes e CI ainda não foram pesquisados; entram nos módulos 7 a 9.

## Padrão de conteúdo

Todo conteúdo novo (inventário, aulas, projetos) é entregue como **página HTML** no mesmo visual do `index.html`, usando o `estilo.css`. O Markdown correspondente fica ao lado, como fonte e para consulta. A página principal aponta para as páginas, e não para os `.md`.

## Atualizar o site

Envie os arquivos novos pelo GitHub (Add file, Upload files), mantendo o mesmo nome e a mesma pasta para substituir o antigo. Um módulo novo traz sempre dois arquivos (`.html` e `.md`) e, quando muda o estilo, o `estilo.css`. O GitHub Pages republica em um ou dois minutos.
