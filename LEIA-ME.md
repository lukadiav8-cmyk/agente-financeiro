# Agente Financeiro — app para iPhone

App instalável (PWA): entradas e saídas, painel por categoria, relatório mensal, metas e análise com o Claude.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro (tela, cálculos, metas, relatório) |
| `manifest.webmanifest` | Nome, ícone e cores do app instalado |
| `sw.js` | Faz o app abrir sem internet e buscar a versão nova sozinho |
| `icons/` | Ícones (tela inicial do iPhone e Android) |

## Publicar (uma vez)

1. Crie uma conta grátis em https://github.com.
2. Crie um repositório **público** chamado `agente-financeiro`.
3. Envie esta pasta para o repositório (o Claude pode fazer isso por você com `git`).
4. No repositório: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
5. Em 1–2 minutos o app estará em `https://SEU-USUARIO.github.io/agente-financeiro/`.

O repositório só contém o código. Seus lançamentos ficam no iPhone, nunca no GitHub.

## Instalar no iPhone

1. Abra o endereço acima no **Safari** (precisa ser o Safari).
2. Toque em **Compartilhar** (quadrado com seta) → **Adicionar à Tela de Início** → **Adicionar**.
3. Abra sempre pelo ícone **Finanças**. Ele abre em tela cheia e funciona offline.

## Atualizar

Abra o Claude Code nesta pasta e peça a mudança. O Claude edita os arquivos, sobe o número `VERSAO` em `sw.js` e envia para o GitHub. Na próxima vez que você abrir o app com internet, ele carrega a versão nova sozinho. Seus dados não são apagados.

## Backup

Os dados ficam só no aparelho. Em **Relatório → Seus dados → Ligar backup automático**, o app pede sua autorização e a frequência (diária, semanal ou mensal). Quando chega a hora, e só se houve mudança, aparece um aviso no topo: toque em **Salvar agora → Salvar em Arquivos → iCloud Drive**. O iPhone não deixa um app da web gravar no iCloud sem esse toque.

Para restaurar ou passar para outro aparelho, use **Importar backup**.

## Claude

Em **Relatório → Analisar com o Claude**, o app copia um resumo (só os totais por categoria) e abre o Claude na sua conta. Cole a mensagem e envie.

## Lançar por voz e por foto

- **Voz (microfone):** fale como no áudio do WhatsApp: "gastei 80 no mercado", "recebi 3.200 de salário". Também entende comandos sobre o último lançamento: "apagar o último", "mudar o último para lazer", "corrigir o último para 120". Sempre pede confirmação. Se o iPhone não liberar o microfone para o app, use o microfone do teclado.
- **Foto (câmera):** fotografe a nota, o cupom ou o comprovante. O app lê o texto no próprio aparelho (nada é enviado para fora), acha o valor total, a data e o tipo de gasto, e mostra para você confirmar. Na primeira vez baixa o leitor (~5 MB).

## Sugestões

Em **Relatório → Enviar sugestão**, quem estiver testando escreve a ideia ou o problema e toca em **Enviar sugestão**. A mensagem vai para um Formulário Google do responsável e cai na planilha **"Sugestões Agente Financeiro (respostas)"** no Google Drive dele (sem abrir WhatsApp). Sem internet, fica guardada no aparelho e é enviada quando a conexão voltar. Ainda dá para mandar **Pelo WhatsApp** (número em `SUG_WHATS`).

Vai junto só a versão do app e o tipo de aparelho, nunca lançamentos ou valores.

Para revisar: abra o Claude Code nesta pasta e peça "veja as sugestões". O Claude lê a planilha, lista as sugestões e só implementa as que você aprovar.
