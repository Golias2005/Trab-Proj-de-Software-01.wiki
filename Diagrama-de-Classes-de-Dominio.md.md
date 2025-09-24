# Diagramas de Classes – Rede Mais Social

Esta página apresenta os diagramas de classes elaborados para o sistema Rede Mais Social, representando tanto a visão geral quanto os dois cenários de casos de uso principais.

## 1. Diagrama Consolidado

<img width="970" height="723" alt="Diagrama" src="https://github.com/user-attachments/assets/8eb7c6ea-ccb8-4bf4-9067-e2e69d87c467" />

### Explicação
O diagrama consolidado mostra as entidades principais do sistema e suas relações.  
Ele integra os dois cenários (Solicitar e Aprovar Afiliação), incluindo:
- Voluntário, CandidatoVoluntario, Afiliacao, ONGParceira, Campanha  
- AdministradorRMS (responsável por avaliar, aprovar e gerar recomendações)  
- EmailValidacao e EmailNotificacao (comunicações automáticas do sistema).  

## 2. Cenário 1 – Solicitar Afiliação (Voluntário)

<img width="910" height="568" alt="DiagramaC1" src="https://github.com/user-attachments/assets/2d3e4335-cf32-4bcc-be49-8817d0063a8e" />

### Explicação
Representa o processo Solicitar Afiliação, em que o voluntário:
- Preenche o Formulário de Afiliação, contendo Perfil**, Habilidades e Interesses.  
- Aceita o Termo de Compromisso.  
- Solicita a Afiliação, que é validada por EmailValidação.  

O foco está nas interações do voluntário com o sistema, sem intervenção do administrador.


## 3. Cenário 2 – Aprovar Afiliação (Administrador R+S)

<img width="910" height="388" alt="DiagramaC2" src="https://github.com/user-attachments/assets/64dd4608-4889-4769-995c-c8e5899eb644" />

### Explicação
Representa o processo Aprovar Afiliação, em que o administrador da Rede Mais Social:
- Avalia os CandidatosVoluntários.  
- Gera recomendações ligando voluntários a ONGParceira e/ou Campanha.  
- Cria o LoginSenha do voluntário.  
- Envia EmailNotificação com o resultado e instruções de acesso.  

O foco está na atuação do AdministradorRMS e nas ações do sistema após a aprovação ou rejeição.

## Conclusão
- O diagrama consolidado fornece uma visão integrada do sistema.  
- Os cenários específicos permitem detalhar e entender melhor os fluxos principais:  
  - Solicitação pelo voluntário.  
  - Aprovação pelo administrador.  
