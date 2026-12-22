<a href="https://mikeshiryu.github.io/vitrine-lp-builder-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="Vitrine. Monte a página da sua empresa sem chamar programador"></a>

# Vitrine

Você escolhe um modelo, troca o texto e a cor vendo como fica, e publica em um endereço seu. Quem preencher o formulário cai direto na sua caixa de entrada.

**[Abrir a demonstração](https://mikeshiryu.github.io/vitrine-lp-builder-showcase/demo/)** | [Ler sobre ele no site](https://mikeshiryu.github.io/projetos/vitrine/) | [Ver no ar](https://vitrinesystem.vercel.app)

É um produto meu e do meu sócio, e o código é fechado. A demonstração usa dados inventados.

<a href="https://mikeshiryu.github.io/vitrine-lp-builder-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: Vitrine, com dados fictícios"></a>

## O caminho de uma página

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-vitrine-celular.svg">
    <img src="./assets/readme/fluxo-vitrine.svg" width="100%" alt="Caminho do dado em Vitrine. 1, Editor: texto e cor, vendo a página. 2, Publicar: um clique. 3, Worker: lê o endereço e entrega a página. 4, Visitante: preenche o formulário. 5, Caixa: o contato chega com consentimento.">
  </picture>
</p>

## O que a gente decidiu

O próprio endereço já diz qual página abrir. Com isso a gente não consulta uma tabela a cada visita e também não tem cache para limpar.

Para usar um domínio próprio, o cliente adiciona um registro só. Assumir o domínio inteiro seria mais simples para nós, mas colocaria o e-mail dele em risco.

Muita gente abre a mesma página em duas abas e esquece. Antes de gravar, o sistema confere se alguém mexeu nela nesse meio-tempo, então uma aba não apaga o que foi feito na outra.

Os contatos têm prazo para serem apagados. Quem cuida disso é uma rotina no banco, em horário fixo, que funciona mesmo se ninguém abrir a tela.

Por último, começamos com a estrutura que já existia e deixamos anotado em que momento vale trocar por uma maior. Assim o custo cresce junto com o uso.

## Um pedaço do código

O cliente escolhe a cor da marca, e este trecho decide se a letra em cima fica branca ou preta. A conta é a mesma das regras de acessibilidade.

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

Escrevi este exemplo só para o README, já que o código do sistema é fechado.

## O que a gente usou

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

| <img src="./assets/readme/tela-editor.png" width="100%" alt="Você edita de um lado e a página muda do outro"> | <img src="./assets/readme/tela-templates.png" width="100%" alt="Os modelos para começar"> |
|---|---|
| Você edita de um lado e a página muda do outro | Os modelos para começar |

| <img src="./assets/readme/tela-paginas.png" width="100%" alt="Todas as páginas da empresa"> | <img src="./assets/readme/tela-publicado.png" width="100%" alt="A página no ar, com endereço próprio"> |
|---|---|
| Todas as páginas da empresa | A página no ar, com endereço próprio |

<img src="./assets/readme/tela-leads.png" width="100%" alt="Quem preencheu o formulário">

Quem preencheu o formulário

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
