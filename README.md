
PROJETO NIVEL INTERMEDIARIO
1. Webhook
Recebe os dados do formulário (nome, email, curso) via POST
2. Nó "Se" (validação)
Verifica se nome, email e curso estão preenchidos

✅ Verdadeiro → segue o fluxo normal
❌ Falso → cai no caminho de erro

3. Editar campos1
Prepara os dados para gravar na planilha
4. Adicionar linha à planilha (Google Sheets)
Grava os dados da inscrição automaticamente
5. Enviar mensagem (Gmail)
Envia email de confirmação para o aluno com nome e curso
6. Error Trigger / Caminho de erro tratado
Quando os dados chegam incompletos, o fluxo desvia para o caminho falso do nó "Se", aciona o nó "Editar campos" e dispara um Gmail de alerta automático para o admin (italosilva2134589@gmail.com) com a mensagem:

"Uma inscrição chegou com dados faltando. Verifique o formulário!"
