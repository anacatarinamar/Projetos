# Automação de leads (Create Studio): resumo da conversa

## Objetivo
Quando entra uma lead, o Claude faz o seguimento sozinho:
- envia o primeiro email ao possível cliente;
- lê e responde às respostas;
- envia follow-ups quando não há resposta;
- cria a proposta quando o cliente mostra interesse;
- manda-me um resumo do estado de todas as leads.

Não quero ter de ir a cada chat dizer "este cliente respondeu, o que segue agora?".

## Decisões já tomadas
- **Registo das leads:** Notion (já tenho lá tudo). Cada lead tem uma fase:
  Nova → Contactada → Respondeu → Proposta enviada → Fechada/Perdida.
- **Email de envio:** olá@createstudio.pt. É um domínio próprio com cPanel e está configurado no Mail do iMac.
  (Confirmar se o endereço tem mesmo acento, "olá@", ou se é "ola@".)
- **Aprovação:** começar com os emails e as propostas em rascunho para eu aprovar. Mais tarde,
  o primeiro contacto e os follow-ups passam a envio automático. Propostas e preços ficam sempre com a minha aprovação.

## Formas de enviar a partir de olá@createstudio.pt
1. **Sessão local no iMac (a que estamos a seguir agora):** o Claude controla o Mail do Mac por script
   e as tarefas agendadas correm no próprio Mac. Limitação: só funciona com o iMac ligado e o Claude aberto.
2. **Alternativa na nuvem (funciona 24/7):**
   - cPanel → Email → Forwarders: reencaminhar olá@createstudio.pt para a minha Gmail.
   - Gmail → Definições → Contas → "Enviar email como": adicionar olá@createstudio.pt
     com SMTP mail.createstudio.pt, porta 465 SSL e a password do email.
   - O conector de Gmail passa a ler e enviar como olá@createstudio.pt.

## Próximos passos
1. Testar se o Claude consegue ler e enviar emails pelo Mail do Mac (com um email de teste para mim).
2. Indicar a base de dados do Notion onde estão as leads, ou criar uma nova com as fases acima.
   (O conector do Notion pode precisar de ser reconectado nas definições de conectores.)
3. Dar um exemplo de proposta já feita, para copiar o formato e o tom.
4. Dizer de onde vêm as leads (formulário do site, email, Instagram…).
5. Montar a tarefa agendada (por exemplo de 30 em 30 minutos) e testá-la com uma lead de exemplo antes de a usar com clientes reais.
