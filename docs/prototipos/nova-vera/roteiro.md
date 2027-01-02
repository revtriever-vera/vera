# Roteiro das 8 cenas · versão final

Abra `index.html?cena=N`. Sem parâmetro, abre a cena 1. A faixa tracejada "Protótipo" no fim da página troca de cena; ela e os avisos tracejados não fazem parte do produto.

O campo "Pergunte ou conte à Vera" fica embaixo, em uma faixa própria, no celular e no computador. O conteúdo rola acima dela e nunca passa por baixo.

## Acerto final

Toques e campos não mudaram em nenhuma cena. O que entrou:

- **Renda não encontrada:** `?cena=1&renda=0` e `?cena=3&renda=0`. O cartão mostra quanto saiu, diz "A Vera não achou a sua renda no extrato" e pergunta "Quanto entra por mês?" ali mesmo. Os cortes continuam na tela. Nada de sobra, falta ou meta até a renda ser informada, no cartão, na linha "Renda não encontrada" dos lançamentos ou por frase.
- **Resposta sobre o campo:** sai sozinha quando o dado muda (extrato enviado, aporte digitado, corte ou assinatura marcados, qualquer correção). Com ela aberta, o botão principal do cartão fica inteiro na área visível.
- **Frases:** "Minha carteira é…", "Tenho…", "Estou com…", "Meus investimentos são…" são lidas. A leitura mostra cada item entendido, e o cartão fica com "Entendi: …" e Desfazer, sem toque a mais.
- **Valor do aporte:** em janeiro o campo diz "É a meta do mês, não dinheiro já guardado." e oferece **Usar a sobra prevista: R$ 1.134,90**.
- **Sua carteira:** agrupada por classe, com o total de cada uma. Salvar uma correção mantém a lista no lugar.

## Como contei

A régua é a de `medidas.md` e de `medidas-da-base.md`.

- **Toque**: todo toque na tela, inclusive o que abre um campo e o que escolhe o arquivo.
- **Campo**: valor digitado. Quando o cursor chega sozinho ao campo, é campo sem toque.
- Fora da conta: achar o extrato ou tirar o print no app do banco, e os passos de senha dentro do app do banco.

## Toques e campos, rodada 2 e rodada 3

| Cena | Até onde | Rodada 2 | Rodada 3 |
|---|---|---|---|
| 1 | ver quanto sobrou | 3 toques, 0 campos | igual |
| 1 | ver quanto falta | 5 toques, 1 campo | igual |
| 1 | ver onde cortar | 7 toques, 1 campo | igual |
| 1 | onde cortar, com a assinatura | 8 toques, 1 campo | igual |
| 2 | classe, por frase | 4 toques, 1 campo | igual |
| 2 | classe e valor, por frase | 4 toques, 2 campos | igual |
| 2 | classe e valor, por dois prints | 6 toques, 1 campo | igual |
| 2 | classe, digitando a divisão | 8 toques, 2 campos | igual |
| 3 | os três cortes | 2 toques | igual |
| 4 | aporte registrado | 1 toque | igual |
| 5 | resultado de janeiro / aporte do mês | 0 / 1 toque | igual |
| 6 | categoria corrigida / desfeita | 3 / +1 | igual |
| 6 | valor corrigido / desfeito | 2 toques, 1 campo / +1 | igual |
| 7 | só gastos | 3 toques | igual |
| 8 | banco conectado, da conta vazia | 6 toques, 3 campos | igual |

Mudar a renda pela tela é novo: 3 toques e 1 campo.

## Cena 1 · Da conta criada à primeira resposta de gastos

`?cena=1` · Conta nova. O campo de baixo mostra o exemplo "Ex.: tenho 15 mil em CDB".

1. Toque em **Enviar extrato**.
2. Toque em **extrato-dezembro-2026.ofx**.
3. Toque em **Permitir e ler**.

Aparece **R$ 550,00** "sobraram em dezembro". **3 toques, 0 campos.**

4. Toque no campo "Quanto você quer guardar por mês?" e digite `1200`.
5. Toque em **Definir meta**.

Aparece "Faltam **R$ 650,00** para a meta de R$ 1.200,00 por mês." **5 toques, 1 campo.**

6. Toque em **Enviar setembro a novembro**.
7. Toque em **extrato-set-a-nov-2026.ofx**.

Aparece **R$ 530,00** "a mais por mês, com 2 cortes." Logo abaixo, antes da lista: Sobra de dezembro R$ 550,00, Janeiro fecha com R$ 1.080,00, Falta para a meta de R$ 1.200,00 R$ 120,00. **7 toques, 1 campo.**

8. Em Assinaturas, toque em **Lingo · idiomas**.

Aparece **R$ 584,90**, com 3 cortes, Janeiro fecha com R$ 1.134,90 e Falta para a meta R$ 65,10. **8 toques, 1 campo.**

## Cena 2 · Da conta criada à primeira resposta de investimentos

`?cena=2` · Conta nova.

1. Toque no campo de baixo e escreva `28 mil em CDB, 14.400 em Tesouro IPCA+ 2035, 9 mil em ETF de ações e 11 mil em fundos imobiliários`.
2. Toque em enviar.
3. Toque em **Permitir e ler**. Aparece **R$ 62.400,00** "em 4 investimentos".
4. Toque no exemplo **60% · 25% · 15%**.

Aparece **Em ações.** "É a classe mais abaixo da sua divisão: 14,4% hoje, meta de 25%." A resposta fica no alto da área visível e o cursor já está em "Valor do aporte". **4 toques, 1 campo.**

5. Digite `1200`.

Aparece **R$ 1.200,00 em ações**, com Ações 14,4% → 16,0%, R$ 9.000,00 → R$ 10.200,00 e Carteira R$ 62.400,00 → R$ 63.600,00. **4 toques, 2 campos.**

Por dois prints: 6 toques, 1 campo. Digitando a divisão: 8 toques, 2 campos.

## Cena 3 · "Quanto posso economizar este mês?"

`?cena=3`

Sem tocar em nada: **R$ 530,00** "a mais por mês, com 2 cortes.", o resumo (sobra, janeiro fecha com, falta para a meta) e só então a lista.

1. Toque em **Lingo · idiomas**. Passa a **R$ 584,90**, com Falta para a meta R$ 65,10.
2. Toque em **Aceitar 3 cortes**.

Aparece **3 cortes aceitos para janeiro**, com Desfazer. **2 toques, 0 campos.**

Em 390×844 o botão de aceitar cabe na primeira tela. Em 360×740 fica uma rolagem abaixo.

## Cena 4 · "Tenho R$ 1.200,00, onde invisto agora?"

`?cena=4`

Sem tocar em nada: **R$ 1.200,00 em ações**, com % e reais antes e depois. Sob o campo: "É a meta do mês, não dinheiro já guardado." e o botão **Usar a sobra prevista: R$ 1.134,90**.

1. Toque em **Registrar aporte de R$ 1.200,00**. **1 toque, 0 campos.**

Perguntando no campo de baixo, a resposta aparece sobre o campo: "O valor do aporte passou a R$ 1.200,00. A resposta está no cartão “Onde invisto agora?”." O aviso e o Desfazer do cartão não mudam.

### Aviso do FGC

Nos dois links, o CDB informado no Nubank substitui o de R$ 28.000,00 do print. A divisão continua em 60% de renda fixa, 25% de ações e 15% de fundos imobiliários.

| Link | Aviso esperado | Aporte de R$ 1.200,00 |
|---|---|---|
| [Acima](index.html?cena=4&fgc=acima) · `?cena=4&fgc=acima` | Você tem R$ 270.000,00 no Nubank. O FGC cobre até R$ 250.000,00 por instituição. | R$ 791,08 em ações e R$ 408,92 em fundos imobiliários |
| [Perto](index.html?cena=4&fgc=perto) · `?cena=4&fgc=perto` | Você tem R$ 238.000,00 no Nubank, perto dos R$ 250.000,00 que o FGC cobre por instituição. | R$ 796,96 em ações e R$ 403,04 em fundos imobiliários |

Para ver a frase sobre renda fixa, mude o aporte para `200000`. Parte dele passa a ir para essa classe. Volte a `1200` e a frase extra deve sumir.

## Cena 5 · A volta no mês seguinte

`?cena=5` · 1º de fevereiro, banco conectado.

Ao abrir: **R$ 1.111,90** "guardados em janeiro: R$ 561,90 a mais que em dezembro. Faltaram R$ 88,10 para a meta de R$ 1.200,00." e **R$ 1.111,90 em ações**.

1. Toque em **Registrar aporte de R$ 1.111,90**. **0 toques para ver, 1 para registrar.**

Sem banco: `?cena=5&banco=0`, 2 toques até a mesma tela.

## Cena 6 · Corrigir a Vera

`?cena=6`

**Valor em dúvida.** O cartão mostra **Falta conferir 1 valor** e nada de classe, valor de aporte ou registrar. **Corrigir valor**, `14400`, **Salvar**: 2 toques, 1 campo. Desfazer: 1 toque.

**Categoria.** **Conferir os 74 lançamentos**, **Cine Bistrô Centro**, **Lazer**: 3 toques. "Só este lançamento" já vem marcado. Desfazer: 1 toque.

Os dois Desfazer são independentes: cada cartão guarda o da sua última mudança, e desfazer um não mexe no outro nem no que veio depois.

**Renda.** Em Lançamentos, toque em **Salário**, digite a renda e toque em **Salvar renda**: 3 toques e 1 campo, contando o de abrir os lançamentos. A linha passa a "Renda informada por você" e mostra, embaixo, o salário do extrato.

## Cena 7 · Sem dado nenhum e com só metade

`?cena=7` · Nenhum número. Perguntar "quanto posso economizar?" responde "Ainda não dá para responder: falta o extrato de dezembro. Toque em Enviar extrato ou em Conectar o banco."

**Digitar os valores**, de memória: 4 toques, 3 campos, sem modelo.

`?cena=7&metade=1` · Gastos com só dezembro; carteira sem divisão.

## Cena 8 · Conectar o banco

`?cena=8`

**Conectar o banco**, **Nubank**, cartão (`4111 1111 1111 1111`, `12/30`, `123`), **Começar 7 dias grátis**, **Autorizar**: 5 toques, 3 campos. Da conta vazia, com o Permitir: 6 toques, 3 campos.

## Testes do acerto final

| Entrada | Resultado |
|---|---|
| `?cena=1&renda=0`, enviar o extrato | "R$ 7.250,00 saíram em dezembro, em 73 gastos." e a pergunta da renda |
| Renda `7460,25` no cartão | "R$ 210,25 sobraram em dezembro"; Desfazer volta à pergunta |
| `?cena=3&renda=0` | "R$ 530,00 a menos de gasto por mês, com 2 cortes."; com a assinatura, R$ 584,90; aceitar: "são R$ 584,90 a menos de gasto no mês" |
| Renda `9100` na linha dos lançamentos | "você guarda R$ 2.434,90 no mês" |
| `ganho 8.400 por mês` | Sobra de dezembro R$ 1.150,00 |
| `Minha carteira é 10 mil em CDB e 5 mil em ações` | Entendi: CDB em renda fixa, R$ 10.000,00; Ações, R$ 5.000,00 |
| `Estou com 12 mil em LCI e 3.500 em ações americanas no exterior` | LCI em renda fixa; Ações americanas no exterior, em exterior |
| `Meus investimentos são 21.300 em Tesouro Selic 2031 e 6 mil em FII renda urbana e varejo` | Tesouro Selic 2031, R$ 21.300,00; FII renda urbana e varejo, R$ 6.000,00 |
| `são 7.250 em CDB, 1.900,50 em FII logística e galpões e 800 em bitcoin` | três itens, nomes inteiros |
| `Tenho 4 mil em ETF de ações americanas e 2.100 em ETF de ações brasileiras` | o primeiro em exterior, o segundo em ações |
| `o CDB é 30 mil`, com carteira | continua sendo correção: R$ 28.000,00 para R$ 30.000,00 |
| Sobra prevista | R$ 1.134,90 na cena 4, R$ 1.080,00 na cena 3, R$ 550,00 na cena 8; em fevereiro não aparece |
| Carteira de 14 itens, corrigir 3 deles | grupos Renda fixa, Ações, Fundos imobiliários, Exterior, Cripto; a linha corrigida fica na tela e com o foco |

## Testes fora do cenário

Frases no campo, em conta nova:

| Frase | Resultado |
|---|---|
| `Tesouro IPCA+ 2035 14.400` | Tesouro IPCA+ 2035, R$ 14.400,00 |
| `LCI 2029 de 22 mil e ETF de ações 6.300` | R$ 28.300,00 em 2 investimentos |
| `Tesouro Selic 2029 8250,40; FII 3100; bitcoin 1,5 mil` | R$ 12.850,40 em 3 investimentos |
| `CDB 110% do CDI venc. 15/08/2031 R$ 7.300 e debêntures 2032 4.750,90` | R$ 12.050,90 em 2 investimentos |
| `Tesouro Prefixado 2031 2033` | Falta conferir 1 valor: "ficou com R$ 2.033,00, mas a frase tinha outro número que pode ser o valor" |
| `LCA 2030` | Falta conferir 1 valor: "esse número pode ser o ano de vencimento" |
| `CDB 2028 3000 2000 e ações 5 mil` | Falta conferir 1 valor no CDB; ações R$ 5.000,00 |

Contas:

| Entrada | Resultado |
|---|---|
| LCI 22 mil + ETF 6.300, exemplo 70 · 30, aporte 1.850 | R$ 1.850,00 em ações; 22,3% → 27,0%; carteira R$ 28.300,00 → R$ 30.150,00 |
| Selic 8.250,40 + FII 3.100 + bitcoin 1,5 mil, divisão 70/20/10 digitada, aporte 640 | R$ 640,00 em renda fixa; faltam R$ 1.192,88 para a meta dela |
| Carteira da Marina, aporte 9.000 | R$ 426,26 em renda fixa e R$ 8.573,74 em ações; "Depois do aporte a carteira vai a R$ 71.400,00, e é nessas classes que falta para a meta." |
| Carteira da Marina, aporte 35.750 | R$ 16.490,00, R$ 15.537,50 e R$ 3.722,50 nas três classes |
| Renda 6.500 | "R$ 750,00 faltaram em dezembro"; faltam R$ 1.950,00 para a meta; aporte em branco |
| Renda 6.900,50 | Faltou em dezembro R$ 349,50; com 2 cortes, janeiro fecha com R$ 180,50; sem o de delivery, "Em janeiro ainda faltam R$ 199,50" |
| Renda 6.600, em fevereiro | "R$ 88,10 faltaram em janeiro. Em dezembro faltaram R$ 650,00."; aporte em branco |
| Renda 8.325,40, pela tela | Sobra de dezembro R$ 1.075,40; lançamentos mostram a renda informada e o salário do extrato |

Perguntas com mês: outubro e agosto (sem extrato), março, janeiro e fevereiro (mês em curso), dezembro em fevereiro. Todas dizem o que a Vera tem e o que falta.

## Testes do aviso do FGC

Casos para o GitHub em 390×844, 360×740 e 1440×900. Em cada tamanho, confira também se o aviso está legível, com a logo ao lado do texto, e se o botão de registrar cabe inteiro acima do campo de escrita.

<details>
<summary>Testes em Playwright para executar com Node na pasta de index.html</summary>

O bloco usa `PW` e `CHROME` quando disponíveis. Com `VERA_ANTES` apontando para o HTML anterior, compara também o conteúdo e a imagem das oito cenas originais.

```js
const assert = require('node:assert/strict');
const { pathToFileURL } = require('node:url');
const { chromium } = require(process.env.PW || 'playwright');

async function check(browser, width, height) {
  const page = await browser.newPage({ viewport: { width, height }, offline: true });
  const card = page.locator('#card-i');
  const warnings = card.locator('.fgc');
  const text = async (el) => (await el.textContent()).replace(/\s+/g, ' ').trim();
  async function open(query, file = 'index.html') {
    await page.goto(pathToFileURL(file).href + '?cena=' + query);
    await page.evaluate(async () => {
      await document.fonts.ready;
      await new Promise((done) => requestAnimationFrame(() => requestAnimationFrame(done)));
    });
  }
  async function read(phrase) {
    await open('2');
    await page.fill('#ask-input', phrase);
    await page.press('#ask-input', 'Enter');
    await page.click('[data-act="permit"]');
    await card.locator('.lines').waitFor();
  }
  for (let i = 1; i <= 8; i++) {
    await open(i);
    assert.equal(await page.locator('.card').count(), 2);
    assert.doesNotMatch(await text(card), /FGC|cobert/i);
    if (process.env.VERA_ANTES) {
      const html = await page.locator('#cards').innerHTML();
      const shot = await page.screenshot();
      await open(i, process.env.VERA_ANTES);
      assert.equal(html, await page.locator('#cards').innerHTML());
      assert.ok(shot.equals(await page.screenshot()), 'Cena ' + i + ' mudou em ' + width);
    }
  }
  for (const [mode, message, stocks, funds, total] of [
    ['acima', 'Você tem R$ 270.000,00 no Nubank. O FGC cobre até R$ 250.000,00 por instituição.', '791,08', '408,92', '304.400,00 → R$ 305.600,00'],
    ['perto', 'Você tem R$ 238.000,00 no Nubank, perto dos R$ 250.000,00 que o FGC cobre por instituição.', '796,96', '403,04', '272.400,00 → R$ 273.600,00']
  ]) {
    await open('4&fgc=' + mode);
    assert.equal(await text(warnings), message);
    assert.ok(await warnings.locator('img.banklogo').evaluate((img) => img.naturalWidth > 0));
    const button = card.locator('[data-act="register"]');
    const box = await button.boundingBox();
    assert.ok(box.y >= 0 && box.y + box.height <= (await page.locator('#ask').boundingBox()).y);
    assert.ok(await warnings.evaluate((el) => el.scrollWidth <= el.clientWidth));
    const answers = card.locator('#i-ans .answer');
    assert.equal(await text(answers.first()), 'R$ ' + stocks + ' em ações');
    assert.equal(await text(answers.last()), 'R$ ' + funds + ' em fundos imobiliários');
    assert.equal(await text(card.locator('#i-res .facts dd')), 'R$ ' + total);
    await page.fill('#ap-in', '200000');
    assert.match(await text(warnings), /renda fixa.*mesmo banco.*sem cobertura/);
    await page.fill('#ap-in', '1200');
    assert.equal(await text(warnings), message);
    await button.click();
    assert.match(await text(card), /Aporte de R\$ 1.200,00 registrado/);
    assert.equal(await text(warnings), message);
  }
  await read('tenho 240 mil em CDB do Nubank e 20 mil em LCI do Itaú');
  assert.equal(await card.locator('.lines li').count(), 2);
  assert.match(await text(warnings), /^Você tem R\$ 240.000,00 no Nubank, perto/);
  await card.locator('[data-act="undo"]').click();
  assert.equal(await warnings.count(), 0);
  await open('5');
  await page.fill('#ask-input', '200 mil em CDB do Nubank e 300 mil em LCI');
  await page.press('#ask-input', 'Enter');
  await card.locator('.notice').waitFor();
  assert.doesNotMatch(await text(card), /FGC|cobert/i);
  for (const phrase of [
    'tenho 300 mil em CDB',
    'tenho 300 mil em Tesouro Selic no Nubank',
    'tenho 224.999,99 em CDB do Itaú e 300 mil em LCI sem banco',
    'tenho 200 mil em CDB do Inter e 50 mil em CDB do Santander',
    'tenho 300 mil em debêntures do Itaú e 300 mil em CRI do Itaú e 300 mil em CRA do Itaú',
    'tenho 300 mil em fundos imobiliários do Itaú e 300 mil em ações do Itaú e 300 mil em cripto no Itaú'
  ]) {
    await read(phrase);
    assert.doesNotMatch(await text(card), /FGC|cobert/i);
  }
  await read('70 mil em conta no C6 Bank e 40 mil em poupança no C6 Bank e 20 mil em CDB do C6 Bank e 35 mil em RDB do C6 Bank e 10 mil em LCI do C6 Bank e 20 mil em LCA do C6 Bank e 30 mil em LCD do C6 Bank');
  assert.match(await text(warnings), /225.000,00 no C6 Bank, perto/);
  await read('250 mil em CDB do Itau e 230 mil em LCA do Banco do Brasil');
  assert.equal(await warnings.count(), 2);
  assert.match(await text(warnings.first()), /250.000,00 no Itaú\. O FGC/);
  assert.match(await text(warnings.last()), /230.000,00 no Banco do Brasil, perto/);
  await page.close();
}

(async () => {
  const browser = await chromium.launch({ executablePath: process.env.CHROME });
  try {
    for (const [width, height] of [[390, 844], [360, 740], [1440, 900]]) {
      await check(browser, width, height);
    }
  } finally {
    await browser.close();
  }
})();
```

</details>

## O que é inventado

- Os 74 lançamentos de dezembro, as 4 assinaturas e os estabelecimentos.
- Janeiro: gastos de R$ 6.688,10, delivery R$ 486,00, lazer R$ 437,00.
- As médias das categorias que o cenário não traz, iguais a dezembro.
- Os exemplos de divisão, o cartão de teste e a tela do banco.
