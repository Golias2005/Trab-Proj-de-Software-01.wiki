# Diagrama de Classes – Rede Mais Social

Este diagrama representa a modelagem conceitual do **domínio do sistema Rede Mais Social**.  
Ele foi construído com base nos **casos de uso e requisitos levantados** na etapa inicial do projeto.

# Diagrama

<img width="970" height="723" alt="Diagrama" src="https://github.com/user-attachments/assets/d3adbb36-3787-44e4-ad03-690a53b1ccc9" />

> O diagrama acima mostra as principais entidades do sistema, seus relacionamentos e multiplicidades.

## Explicação

- **CandidatoVoluntario**: representa uma pessoa que solicita participação na plataforma.  
  - Pode se tornar um **Voluntário** após aprovação e aceite do termo de compromisso.  

- **Voluntário**: usuário ativo que preenche o **Formulário de Afiliação** contendo dados de **Perfil**, **Habilidades** e **Interesses**.  

- **ONGParceira** e **Campanha**: entidades que recebem recomendações e interações do voluntário.  

- **AdministradorRMS**: responsável por avaliar candidatos, aprovar afiliações e gerar recomendações.  
  - Também cria logins e senhas, além de enviar **EmailNotificação**.  

- **Afiliação**: processo solicitado pelo voluntário e validado por **EmailValidação**.  

- **Comunicação por Email**:  
  - A plataforma envia notificações automáticas ao voluntário durante o processo de afiliação.  
  - Emails são usados tanto para **validação da conta** quanto para **informes de aprovação/reprovação**.  

## Considerações sobre o desenvolvimento  
- Os relacionamentos incluem **cardinalidades** que expressam restrições (ex.: um voluntário pode ter várias habilidades e interesses).  
- A modelagem reflete os fluxos descritos nos **casos de uso** da afiliação de voluntários e aprovação pela Rede Mais Social.  
