
#
<img width="511" alt="Captura de Tela 2025-05-11 às 14 45 06" src="https://github.com/user-attachments/assets/0977f889-1bd6-4a73-80ff-1b602a3190aa" />

---
# Diagrama de sequência de projeto do caso de uso principal do sistema.



<img width="645" alt="Captura de Tela 2025-05-11 às 14 42 26" src="https://github.com/user-attachments/assets/10bede94-2ced-4944-a678-72693a745e4e" />


# 📈 Diagrama de Sequência com Padrões GRASP Aplicados

<img width="962" alt="Captura de Tela 2025-05-11 às 14 49 55" src="https://github.com/user-attachments/assets/92c3060f-1941-4353-8c91-4d05faa23b90" />


# Explicação dos Padrões GRASP Aplicados

## 🎯 1. Criador (Creator)
- **Aplicação:**  
  O objeto **Sistema** continua sendo responsável por iniciar a ação, mas quem cria e gerencia a consulta agora é o **Gerenciador de Consultas**.

- **Motivo:**  
  O **Sistema** não deve se sobrecarregar com responsabilidades. Quem gerencia a lógica de consultas é o mais adequado para criar e manipular esses objetos.



## 📖 2. Especialista da Informação (Information Expert)
- **Aplicação:**  
  O **Gerenciador de Consultas** tem as informações necessárias sobre as agendas e consultas, então ele realiza a verificação de disponibilidade e o registro.

- **Motivo:**  
  Esse padrão garante que cada objeto faça apenas o que tem informação suficiente para fazer bem feito.  
  O **Sistema** não precisa conhecer os detalhes das consultas, apenas delega.



## 📦 3. Alta Coesão (High Cohesion)
- **Aplicação:**  
  Criamos o objeto **Notificador** que centraliza a responsabilidade de enviar notificações.

- **Motivo:**  
  Antes, o **Sistema** cuidava de tudo (marcar consulta, verificar horários, notificar).  
  Agora, ele apenas coordena, e cada objeto faz sua parte.



## 🔗 4. Baixo Acoplamento (Low Coupling)
- **Aplicação:**  
  O **Sistema** não se comunica diretamente com o **Recepcionista** nem se preocupa em enviar lembretes.  
  Isso agora é função do **Notificador**.

- **Motivo:**  
  Assim, o **Sistema** fica menos dependente de outras classes.  
  Se amanhã mudar a forma de envio de notificações (e-mail, SMS, WhatsApp), apenas o **Notificador** precisará ser alterado.
