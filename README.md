<a href="https://mikeshiryu.github.io/vitrine-lp-builder-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="Vitrine. Sua empresa publica a própria página, sem programador"></a>

# Vitrine

Escolha um modelo, troque texto e cor vendo o resultado, publique num endereço próprio e receba os contatos numa caixa de entrada.

**[Abrir a demonstração](https://mikeshiryu.github.io/vitrine-lp-builder-showcase/demo/)** | [A história no site](https://mikeshiryu.github.io/projetos/vitrine/) | [Ver no ar](https://vitrinesystem.vercel.app)

Produto meu e do meu sócio, com código fechado. A demonstração usa dados fictícios.

<a href="https://mikeshiryu.github.io/vitrine-lp-builder-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: Vitrine, com dados fictícios"></a>

## O caminho de uma página

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-vitrine-celular.svg">
    <img src="./assets/readme/fluxo-vitrine.svg" width="100%" alt="Caminho do dado em Vitrine. 1, Editor: texto e cor, vendo a página. 2, Publicar: um clique. 3, Worker: lê o endereço e entrega a página. 4, Visitante: preenche o formulário. 5, Caixa: o contato chega com consentimento.">
  </picture>
</p>

## Decisões técnicas

| Escolhemos | Em vez de | Porque |
|---|---|---|
| Descobrir a página pelo próprio endereço | Consultar uma tabela de rotas | Sem consulta e sem cache para invalidar |
| Pedir um único registro para o domínio próprio | Assumir o domínio inteiro | O e-mail do cliente continua onde está |
| Gravar só se a página não mudou desde a leitura | Deixar o último a salvar vencer | Duas abas abertas não apagam o trabalho uma da outra |
| Limpar os contatos vencidos num horário fixo, no banco | Limpar quando alguém abre a tela | O prazo vale mesmo sem ninguém olhando |
| Começar pela estrutura que já existia, com gatilho escrito para trocar | Pagar pela maior desde o início | O custo cresce junto com o uso |

## Um pedaço por dentro

O cliente escolhe a cor da marca. O texto por cima decide sozinho se fica claro ou escuro, pela conta de contraste das regras de acessibilidade.

```ts
const luz = (hex: string) => {
  const [r, g, b] = [1, 3, 5]
    .map((i) => parseInt(hex.slice(i, i + 2), 16) / 255)
    .map((c) => (c <= 0.04045 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
};

export const textoSobre = (marca: string) =>
  1.05 / (luz(marca) + 0.05) >= 4.5 ? "#ffffff" : "#111111";
```

Exemplo escrito para este README. O código do sistema é fechado.

## Do que é feito

| Peça | Onde entra |
|---|---|
| React, TypeScript e Tailwind | Editor e painel |
| Supabase | Contas, páginas, contatos e permissões |
| Cloudflare Workers | Entrega das páginas publicadas |
| Next.js | Site do produto |
| Vitest e Playwright | Testes da regra e do caminho inteiro no navegador |

<details>
<summary><b>Ver as telas</b></summary>
<br>

| <img src="./assets/readme/tela-editor.png" width="100%" alt="A página muda enquanto você edita"> | <img src="./assets/readme/tela-templates.png" width="100%" alt="Modelos prontos para cada tipo de negócio"> |
|---|---|
| A página muda enquanto você edita | Modelos prontos para cada tipo de negócio |

| <img src="./assets/readme/tela-paginas.png" width="100%" alt="Todas as páginas da empresa, com miniatura"> | <img src="./assets/readme/tela-publicado.png" width="100%" alt="Um clique e a página ganha endereço próprio"> |
|---|---|
| Todas as páginas da empresa, com miniatura | Um clique e a página ganha endereço próprio |

<img src="./assets/readme/tela-leads.png" width="100%" alt="Os contatos que chegam pelo formulário">

Os contatos que chegam pelo formulário

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
