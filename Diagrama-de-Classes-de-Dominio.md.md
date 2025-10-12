# Diagramas de Classes – Rede Mais Social

Esta página apresenta os diagramas de classes elaborados para o sistema Rede Mais Social, representando tanto a visão geral quanto os dois cenários de casos de uso principais.

## 1. Diagrama Consolidado

<img width="1216" height="885" alt="DiagramaCenario01" src="https://github.com/user-attachments/assets/0548fd47-efa9-4041-a30b-3c45818b450a" />


### Explicação
O diagrama consolidado mostra as entidades principais do sistema e suas relações.  
Ele integra os dois cenários (Solicitar e Aprovar Afiliação), incluindo:
- Voluntário, CandidatoVoluntario, Afiliacao, ONGParceira, Campanha  
- AdministradorRMS (responsável por avaliar, aprovar e gerar recomendações)  
- EmailValidacao e EmailNotificacao (comunicações automáticas do sistema).  

## 2. Cenário 1 – Solicitar Afiliação (Voluntário)

<img width="1216" height="885" alt="DiagramaCenario01" src="https://github.com/user-attachments/assets/c9a3f7d3-59e5-4fd9-af09-4978bb9cdb0e" />

### Explicação
Representa o processo Solicitar Afiliação, em que o voluntário:
- Preenche o Formulário de Afiliação, contendo Perfil**, Habilidades e Interesses.  
- Aceita o Termo de Compromisso.  
- Solicita a Afiliação, que é validada por EmailValidação.  

O foco está nas interações do voluntário com o sistema, sem intervenção do administrador.


## 3. Cenário 2 – Aprovar Afiliação (Administrador R+S)

<img width="1298" height="652" alt="DiagramaCenario02" src="https://github.com/user-attachments/assets/15fdb667-1928-4181-b577-56e282b4be1b" />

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
