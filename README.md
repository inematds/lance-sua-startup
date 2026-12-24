# Lance sua Startup — seu produto em 59 sites de lançamento

[![Lance sua Startup](guia/assets/banner.jpg)](https://inematds.github.io/lance-sua-startup/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Lance sua Startup é um kit gratuito para quem criou um app, site ou SaaS e quer que ele apareça na internet. Ele reúne
59 sites de lançamento e diretórios (como Product Hunt, G2 e diretórios de IA), que dão visitas e links de volta
para o seu site, os chamados *backlinks*, que ajudam no Google. Um script monta o plano na ordem certa e guarda o
andamento, e um prompt pronto faz o seu agente de IA preencher os formulários por você. Para usar: Python 3, o Claude
Code com a extensão do Chrome e um e-mail só para os cadastros.

## 📖 Guia de uso

Guia completo (landing + passo a passo + tabela com filtros): **https://inematds.github.io/lance-sua-startup/guia/**

## O que tem no kit

| Arquivo | O que faz |
|---|---|
| `sites/sites.json` · `sites/sites.csv` | os 59 sites: link de envio, força estimada, custo, selo, se precisa de você, dicas |
| `lancar.py` | `lista` (filtros), `checa` (ficha), `plano` (4 grupos + rastreador), `marca`, `status`, `confere` |
| `agente/PROMPT-LANCAMENTO.md` | o prompt para colar no agente: entrevista → ficha → plano → envio, com 2 portões de aprovação |
| `marca/marca.modelo.json` | modelo da ficha da marca (textos, logo, números com fonte, orçamento, aceita selo) |
| `exemplo/` | ficha pronta de um projeto real do INEMA, para testar o plano antes de preencher a sua |
| `scripts/junta_sites.py` | junta a pesquisa em `sites/` e atualiza a tabela dos guias |

**Força** é uma estimativa (alta, média, baixa) pelo tamanho e reputação do site, não um número oficial de autoridade.
Preços e regras dos sites mudam: o campo `conferido_em` diz quando cada um foi aberto, e o agente confere na hora do envio.

## Os 4 grupos do plano

Com orçamento 0 e sem selo (a ficha de exemplo), o plano hoje fica: **A = 22 · B = 0 · C = 23 · D = 14**.

| Grupo | O que entra | Quem faz |
|---|---|---|
| **A** | grátis, sem selo, sem precisar de você | o agente, do mais forte ao mais fraco |
| **B** | pede selo no seu site, ou é pago dentro do orçamento | o agente, depois do seu `sim <id>` |
| **C** | lançamento com dia marcado, comunidade, verificação (Product Hunt, Hacker News…) | você |
| **D** | só pago e orçamento 0, ou pede selo e você disse não | ninguém |

## Quanto custa

O guia e o kit são gratuitos. Para o agente preencher os formulários, você precisa de um plano pago do Claude: confira o preço no site oficial. O kit não usa chave de API. Alguns sites de lançamento cobram, mas o padrão é orçamento zero e nada é pago sem o seu sim.

- **🧠 IA:** O Claude Code faz a entrevista, preenche a ficha, envia os cadastros pelo Chrome e escreve rascunhos. Isso gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** O lancar.py lista os sites, checa a ficha, monta o plano, guarda o andamento e confere as listagens. Roda em Python 3, sem gastar IA.
- **🔌 Serviço externo:** Nenhuma API paga no código. Os sites de lançamento são externos: há grátis, grátis com opção paga e só pagos.

## O que vem no kit

Este kit serve para divulgar seu app, site ou SaaS em sites de lançamento e diretórios, com um plano em ordem e a sua IA preenchendo os formulários com a sua aprovação. Para isso, você recebe:

**As peças principais**

- **[Lista de 59 sites](sites/sites.json)**: reúne link de envio, força estimada, custo e dicas, e diz se o site pede selo (o emblema dele na sua página) ou a sua ação.
- **[Programa de plano e andamento](lancar.py)**: filtra os sites, separa tudo em 4 grupos por custo, selo e quem faz, e guarda a situação de cada envio.
- **[Conferência da ficha](lancar.py)**: aponta campo vazio, texto longo demais, logo que não existe e número sem fonte antes de montar o plano.
- **[Conferência das listagens](lancar.py)**: abre os links de listagem que você anotou e procura o endereço do seu site em cada página.
- **[Prompt de lançamento](agente/PROMPT-LANCAMENTO.md)**: orienta a IA a entrevistar você, preencher a ficha e enviar site por site, com duas paradas para a sua aprovação.
- **[Modelo da ficha da marca](marca/marca.modelo.json)**: organiza textos, logo, capturas de tela, números com fonte, orçamento e se você aceita selo.

**O que vem junto**

- **[Exemplo preenchido](exemplo/marca.json)**: traz a ficha de um projeto real, com logo e captura de tela, para você testar o plano antes de fazer a sua.
- **[Lista em planilha](sites/sites.csv)**: mostra os mesmos 59 sites num arquivo que abre no Excel ou no Google Planilhas.
- **[Prompt em inglês e espanhol](agente/PROMPT-LANCAMENTO.en.md)**: traz o mesmo roteiro da IA para quem trabalha em inglês; há também a versão em espanhol.
- **[Atualizador da lista](scripts/junta_sites.py)**: junta os arquivos da pesquisa, barra site repetido ou campo inválido e refaz a lista, a planilha e a tabela do guia.

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/inematds/lance-sua-startup && cd lance-sua-startup` | 🧠 você |
| 2 | Ver os sites e filtros | `python3 lancar.py lista --agente --gratis` | ⚙️ script |
| 3 | Testar com o exemplo | `python3 lancar.py plano --marca exemplo/marca.json --saida exemplo/trabalho` | ⚙️ script |
| 4 | Preparar e-mail de cadastro, logo e capturas em `marca/` (ex.: `marca/logo-512.png`, `marca/captura-1.png`) | — | 🧠 você |
| 4b | Instalar o Claude Code (plano pago do Claude) e a extensão Claude in Chrome; conectar com `/chrome` | `curl -fsSL https://claude.ai/install.sh \| bash` | 🧠 você |
| 5 | Colar o prompt no agente (na pasta do kit) | conteúdo de `agente/PROMPT-LANCAMENTO.md` | 🤖 agente |
| 6 | Entrevista e ficha da marca até `ficha OK` | `python3 lancar.py checa` | 🤖 agente + 🧠 você |
| 7 | Portão 1 | você escreve `ficha aprovada` | 🧠 você |
| 8 | Plano em 4 grupos + rastreador; procura se já está listado | `python3 lancar.py plano` · `marca <id> ja-listado` | 🤖 agente |
| 9 | Portão 2 | você escreve `plano aprovado` | 🧠 você |
| 10 | Envio site por site (grupo A), com comprovante | `python3 lancar.py marca <id> enviado --comprovante "..."` | 🤖 agente |
| 11 | Grupo B: custo ou selo, um por um | você escreve `sim <id>` ou `não <id>` | 🧠 você |
| 12 | Grupo C: o agente deixa o texto em `trabalho/rascunhos/<id>.md`, você publica | `python3 lancar.py status` | 🤖 agente + 🧠 você |
| 13 | Em 1 a 2 semanas: quais listagens estão no ar | `python3 lancar.py confere` | ⚙️ script |

## Regras do agente

Nunca paga nada (nem US$ 1) e nunca põe selo no seu site sem o seu sim para aquele site. Só usa textos e números da
ficha; número sem fonte é recusado pelo `checa`. Captcha, telefone, documento ou pergunta que a ficha não responde:
ele marca o site como `sua-vez` e segue. Não posta em comunidade com a sua conta pessoal e não envia duas vezes.

## Atualizar a lista

Edite um lote em `sites/pesquisa/` (ou crie `lote6.json` com os mesmos campos) e rode:

```bash
python3 scripts/junta_sites.py
```

## Licença

MIT. Feito pelo [INEMA.CLUB](https://inema.club).
