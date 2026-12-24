# Política de Privacidade — FísiK

**Última atualização:** 24 de dezembro de 2026

Esta política descreve quais dados o aplicativo FísiK coleta, como os usa e como você pode exercer seus direitos.

---

## 1. Quem somos

FísiK é um aplicativo de estudo de Física desenvolvido por Lucas Miranda. Para dúvidas sobre esta política, entre em contato pelo e-mail: **lmfmobile.support@gmail.com**

---

## 2. Dados coletados e finalidade

### 2.1 Conta de usuário (opcional)

Se você criar uma conta, coletamos:

| Dado | Finalidade |
|---|---|
| Endereço de e-mail | Cadastro, login e recuperação de senha |
| Nome de usuário | Exibição no perfil dentro do app |
| Identificador único de conta | Associar seus dados à sua conta |

A criação de conta é **opcional**. Sem conta (modo visitante), o app cria uma sessão anônima, com um identificador aleatório, sem nome nem e-mail.

### 2.2 Progresso e conteúdo gerado pelo usuário

| Dado | Finalidade |
|---|---|
| XP, streaks e progresso nas disciplinas | Gamificação e acompanhamento de evolução |
| Listas de exercícios e histórico de atividades | Sincronização entre dispositivos |
| Respostas e anotações de exercícios | Exibição local e, se logado, sincronização |

Esses dados ficam no seu aparelho e são sincronizados com nossos servidores: ligados à sua conta, se você tiver uma, ou ao identificador da sessão anônima, no modo visitante.

### 2.3 Câmera, fotos e microfone

O app solicita acesso à câmera e à galeria somente quando você tira uma foto ou importa a imagem de um enunciado para o solucionador ou o assistente. Essas ações são sempre iniciadas por você.

A imagem é enviada, por meio do nosso servidor, a provedores terceirizados de inteligência artificial, só para gerar a resolução. Ela **não é armazenada** nos nossos servidores. Se esse envio falhar, o app lê o texto da imagem no próprio aparelho, com o Google ML Kit, e usa o texto como pergunta.

O microfone é usado apenas para ditar perguntas por voz. O app não grava nem armazena o áudio; a transcrição é feita pelo serviço de reconhecimento de voz do seu aparelho.

### 2.4 Perguntas ao assistente e solucionador de IA

Quando você usa o assistente ou o solucionador, o enunciado, a pergunta ou a imagem é enviado, por meio do nosso servidor, a provedores terceirizados de inteligência artificial de mercado para gerar a resposta. Esses provedores não recebem seu e-mail nem sua identidade, só o conteúdo enviado. Eles seguem seus próprios termos e políticas de privacidade, publicamente disponíveis em seus respectivos sites.

### 2.5 Identificador de dispositivo (modo visitante)

Se você usa o app sem criar conta (modo visitante), coletamos um identificador do seu aparelho (o `ANDROID_ID`) só para aplicar o limite de uso gratuito de IA por dispositivo, evitando abuso do limite ao reinstalar o app. Esse identificador não é usado para publicidade, não é compartilhado com terceiros e não é vinculado a nenhuma informação pessoal. Ao criar uma conta, esse controle deixa de ser necessário.

### 2.6 Notificações

Se você ativar os lembretes de estudo, o app agenda notificações locais. Nenhum dado é enviado a servidores para essa finalidade.

### 2.7 Anúncios (Google AdMob)

Usuários nos planos gratuito ou visitante veem anúncios exibidos pelo Google AdMob (banner, nativo, intersticial, de abertura do app e vídeo recompensado). Para veicular e medir esses anúncios, o Google AdMob pode coletar o identificador de publicidade do seu aparelho e outros dados de dispositivo, conforme a [Política de Privacidade do Google](https://policies.google.com/privacy) e a [Política de Publicidade da Google](https://policies.google.com/technologies/ads). Você pode limitar a personalização de anúncios nas configurações de privacidade do seu Android (Configurações > Google > Anúncios). Usuários nos planos Lite, Premium e Pro não veem anúncios.

### 2.8 Compras e assinaturas (Google Play Billing)

Se você assinar um plano pago (Lite, Premium ou Pro), o pagamento é processado inteiramente pelo Google Play — nunca recebemos nem armazenamos dados do seu cartão de crédito ou meio de pagamento. Recebemos do Google apenas a confirmação técnica da compra (produto assinado, status e data de expiração) para liberar os recursos do plano na sua conta e para processar renovações e cancelamentos.

### 2.9 Relatórios de erro

Quando o app encontra um erro inesperado, enviamos aos nossos servidores um relatório técnico para corrigir o problema: tipo e mensagem do erro, trecho do código onde ocorreu (stack trace), versão do app, plataforma e o identificador da sua conta ou sessão, se houver. Não incluímos senha nem foto.

### 2.10 Segurança do app e do aparelho

Para detectar fraude, automação e versões adulteradas do app, usamos:

- **freeRASP, da Talsec:** verifica sinais como root, emulador, depuração, VPN, modo desenvolvedor e instalação fora da loja oficial. Quando um sinal aparece, registramos nos nossos servidores o tipo do sinal, a plataforma, a versão do app e o identificador da sua conta ou sessão, se houver. O freeRASP também envia à Talsec dados técnicos de diagnóstico: estado de segurança do app e do aparelho, modelo do aparelho, identificadores anônimos do app e do aparelho, endereço IP e, a partir dele, operadora e localização aproximada (país, região e cidade).
- **Google Play Integrity:** em pedidos à IA, o app pode pedir ao Google uma confirmação de que o app e o aparelho são legítimos. Nosso servidor confere essa confirmação com o Google.

Esses dados não são usados para publicidade.

---

## 3. Compartilhamento de dados

Utilizamos os seguintes provedores de serviço:

| Provedor | Finalidade | Política |
|---|---|---|
| **Supabase** | Autenticação e sincronização de dados | supabase.com/privacy |
| **Provedores de IA terceirizados** | Geração de respostas de IA | Políticas de privacidade públicas de cada provedor |
| **Google AdMob** | Veiculação e medição de anúncios (planos gratuito/visitante) | policies.google.com/privacy |
| **Google Play Billing** | Processamento de pagamento de assinaturas | policies.google.com/privacy |
| **Google Play Integrity** | Verificação de que o app e o aparelho são legítimos | policies.google.com/privacy |
| **Talsec (freeRASP)** | Detecção de fraude e de adulteração do app | docs.talsec.app |

Não vendemos nem alugamos seus dados a terceiros. O compartilhamento com o Google AdMob (item acima) é limitado ao necessário para veicular e medir anúncios, sob a política de privacidade do próprio Google.

---

## 4. Retenção de dados

- **Dados de conta:** mantidos enquanto a conta existir.
- **Dados de progresso:** mantidos enquanto a conta existir.
- Ao excluir a conta pelo app, os dados são removidos dos nossos servidores **imediatamente**. Pedidos por e-mail são atendidos em até **7 dias úteis**.
- Relatórios de erro e registros de segurança podem ser mantidos depois da exclusão, sem o identificador da conta.

---

## 5. Seus direitos

Você pode a qualquer momento:

- **Acessar** seus dados: entre em contato pelo e-mail de suporte.
- **Excluir sua conta e dados:** vá em *Perfil > Configurações > Excluir conta* dentro do app, ou acesse: **https://lucasmirandafr.github.io/fisik-legal/account_deletion** (instruções também disponíveis sem precisar abrir o app)
- **Exportar seus dados:** entre em contato pelo e-mail de suporte.

---

## 6. Crianças

O FísiK não é direcionado a crianças menores de 13 anos e não coleta intencionalmente dados delas. Se você acredita que uma criança nos forneceu dados, entre em contato para que possamos removê-los.

---

## 7. Segurança

Os dados em trânsito são protegidos por TLS. Os dados de autenticação são gerenciados pelo Supabase, que segue padrões de segurança da indústria.

---

## 8. Alterações nesta política

Publicaremos atualizações nesta página. A data no topo indica a versão vigente. Mudanças significativas serão comunicadas no app.

---

## 9. Contato

**E-mail:** lmfmobile.support@gmail.com
