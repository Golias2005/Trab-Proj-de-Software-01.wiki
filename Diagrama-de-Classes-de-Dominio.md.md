# Diagramas de Classes – Rede Mais Social (Refeitos)

Esta página apresenta os diagramas de classes elaborados para o sistema Rede Mais Social, representando tanto a visão geral quanto os dois cenários de casos de uso principais.

## 1. Diagrama Consolidado

Diagrama antigo:
<img width="945" height="720" alt="image" src="https://github.com/user-attachments/assets/f1ff2b26-c523-431a-8c88-556b609f6e33" />

Diagrama refeito:
![foto diagrama completo](https://github.com/user-attachments/assets/29ac6a55-0218-40a0-a388-cee7effd44d6)

### Explicação
O diagrama consolidado mostra as entidades principais do sistema e suas relações.  
Ele integra os dois cenários (Solicitar e Aprovar Afiliação), incluindo:
- Voluntário, CandidatoVoluntario, Afiliacao, ONGParceira, Campanha  
- AdministradorRMS (responsável por avaliar, aprovar e gerar recomendações)  
- EmailValidacao e EmailNotificacao (comunicações automáticas do sistema).  

## 2. Cenário 1 – Solicitar Afiliação (Voluntário)

Diagrama antigo:
(Perdi o arquivo)

Diagrama refeito:
![foto diagrama 1](https://github.com/user-attachments/assets/9ead08b2-79e4-4287-948e-6fbf57bcc026)

### Explicação
Representa o processo Solicitar Afiliação, em que o voluntário:
- Preenche o Formulário de Afiliação, contendo Perfil**, Habilidades e Interesses.  
- Aceita o Termo de Compromisso.  
- Solicita a Afiliação, que é validada por EmailValidação.  

O foco está nas interações do voluntário com o sistema, sem intervenção do administrador.


## 3. Cenário 2 – Aprovar Afiliação (Administrador R+S)

Diagrama antigo:
(Perdi o arquivo)

Diagrama novo:
![foto diagrama 2](https://github.com/user-attachments/assets/c4e13e1d-eaae-474a-8fe5-63f0ea32d297)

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
