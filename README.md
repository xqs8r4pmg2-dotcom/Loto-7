# 🎱 Loto 7 — Takarakuji Japão

Site para consultar todos os resultados da Loto 7 (ロト7) japonesa desde janeiro de 2025, ver estatísticas dos números e gerar palpites. Em português, inglês e japonês.

**🔗 Abrir o site:** [https://xqs8r4pmg2-dotcom.github.io/Loto-7/](https://xqs8r4pmg2-dotcom.github.io/Loto-7/) · [English](https://xqs8r4pmg2-dotcom.github.io/Loto-7/en.html) · [日本語](https://xqs8r4pmg2-dotcom.github.io/Loto-7/ja.html)

<img src="screenshot.jpg" alt="Tela do Loto 7 no celular" width="300">

## O que ele faz

- Tabela com todos os sorteios desde 2025, com filtro por ano
- Estatísticas de frequência dos números
- Gerador de palpites, com opção de salvar os palpites
- Backup e restauração dos palpites e sorteios adicionados
- 3 idiomas: português, inglês e japonês

> ⚠️ Este site **não prevê** resultados. A chance do 1º prêmio é sempre 1 em 10.295.472, qualquer que seja a combinação. É uma ferramenta estatística e recreativa: jogue com responsabilidade e confira sempre o resultado no site oficial.

## Tecnologia

- HTML, CSS e JavaScript puro, sem build e sem dependências
- Publicado no GitHub Pages

---

## Para desenvolvedores

### Estrutura (tudo na raiz, sem subpastas)

```
index.html   → versão em português (página inicial)
en.html      → versão em inglês
ja.html      → versão em japonês
draws.json   → ÚNICA fonte de dados dos sorteios. As 3 páginas leem daqui.
```

Nenhuma subpasta é necessária, de propósito, para evitar que uploads pelo celular baguncem as pastas.

### Como os 3 idiomas ficam sincronizados

As páginas **não têm os números dos sorteios copiados dentro delas**. Toda vez que uma página abre, ela busca `draws.json` via `fetch()`. Por isso:

- **Atualizar um sorteio novo = editar `draws.json` uma única vez.** As 3 páginas passam a mostrá-lo sozinhas.
- O campo `"o"` (observações) de cada sorteio já vem com as 3 traduções: `{ "pt": "...", "en": "...", "ja": "..." }`.

### Testar localmente

Abrir o `.html` direto no navegador (duplo clique) **não funciona**: o navegador bloqueia o `fetch()` de `draws.json` com `file://`. Rode um servidor local simples:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000/index.html
```

### Onde ficam os dados salvos pelo usuário

- Sorteios adicionados à mão (botão "Adicionar Novo") e palpites salvos ficam no `localStorage` do navegador: só no aparelho de quem usou, não vão para o GitHub nem para outros visitantes.

---

### In English

A Japanese Loto 7 results site: every draw since January 2025, number-frequency statistics and a pick generator, in Portuguese, English and Japanese. Plain HTML/JS on GitHub Pages, with all draws in a single `draws.json`. It does not predict results.
