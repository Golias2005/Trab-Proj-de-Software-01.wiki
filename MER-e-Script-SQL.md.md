# MER e Script SQL

## MER

<img width="1031" height="741" alt="MER" src="https://github.com/user-attachments/assets/a1e7888a-5ca0-44c0-a73b-d7d71707b99f" />

## Script SQL

-- 🎯 REDE MAIS SOCIAL - SCRIPT MYSQL
-- Criação do Banco de Dados
CREATE DATABASE IF NOT EXISTS rede_mais_social;
USE rede_mais_social;

-- 1️⃣ TABELAS PRINCIPAIS
CREATE TABLE candidato (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    email_validado BOOLEAN DEFAULT FALSE,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE representante (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20),
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE afiliacao_entidade (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome_entidade VARCHAR(100) NOT NULL,
    certidoes_ok BOOLEAN DEFAULT FALSE,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE termo_compromisso (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    descricao TEXT,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2️⃣ TABELAS DE HERANÇA (Pessoa Física/Jurídica)
CREATE TABLE pessoa_fisica (
    id INT PRIMARY KEY,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    antecedentes_ok BOOLEAN DEFAULT TRUE,
    data_nascimento DATE,
    FOREIGN KEY (id) REFERENCES candidato(id) ON DELETE CASCADE
);

CREATE TABLE pessoa_juridica (
    id INT PRIMARY KEY,
    cnpj VARCHAR(18) UNIQUE NOT NULL,
    certidoes_ok BOOLEAN DEFAULT FALSE,
    id_representante INT,
    razao_social VARCHAR(100),
    FOREIGN KEY (id) REFERENCES candidato(id) ON DELETE CASCADE,
    FOREIGN KEY (id_representante) REFERENCES representante(id)
);

-- 3️⃣ PROCESSO DE AFILIAÇÃO
CREATE TABLE pedido_afiliacao (
    id INT AUTO_INCREMENT PRIMARY KEY,
    data DATE NOT NULL,
    status ENUM('PENDENTE', 'EM_ANALISE', 'APROVADO', 'REPROVADO') DEFAULT 'PENDENTE',
    data_decisao DATE,
    id_candidato INT NOT NULL,
    id_afiliacao_entidade INT,
    observacoes TEXT,
    FOREIGN KEY (id_candidato) REFERENCES candidato(id),
    FOREIGN KEY (id_afiliacao_entidade) REFERENCES afiliacao_entidade(id)
);

CREATE TABLE condicao_termo (
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao TEXT NOT NULL,
    id_termo INT NOT NULL,
    obrigatorio BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (id_termo) REFERENCES termo_compromisso(id) ON DELETE CASCADE
);

CREATE TABLE aceite (
    id INT AUTO_INCREMENT PRIMARY KEY,
    data_aceite DATE NOT NULL,
    status ENUM('PENDENTE', 'ACEITO', 'RECUSADO') DEFAULT 'PENDENTE',
    id_pedido INT NOT NULL,
    id_termo INT NOT NULL,
    FOREIGN KEY (id_pedido) REFERENCES pedido_afiliacao(id),
    FOREIGN KEY (id_termo) REFERENCES termo_compromisso(id)
);

CREATE TABLE item_aceite (
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao TEXT,
    aceito BOOLEAN DEFAULT FALSE,
    id_aceite INT NOT NULL,
    data_aceite TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (id_aceite) REFERENCES aceite(id) ON DELETE CASCADE
);

-- 4️⃣ AVALIAÇÃO E VOLUNTARIADO
CREATE TABLE avaliacao (
    id INT AUTO_INCREMENT PRIMARY KEY,
    data DATE NOT NULL,
    resultado ENUM('APROVADO', 'REPROVADO', 'PENDENTE_CORRECOES') DEFAULT 'PENDENTE_CORRECOES',
    comentario TEXT,
    id_pedido INT NOT NULL,
    id_representante INT NOT NULL,
    FOREIGN KEY (id_pedido) REFERENCES pedido_afiliacao(id),
    FOREIGN KEY (id_representante) REFERENCES representante(id)
);

CREATE TABLE voluntario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    data_inicio DATE NOT NULL,
    ativo BOOLEAN DEFAULT FALSE,
    id_candidato INT UNIQUE NOT NULL,
    id_pedido INT UNIQUE NOT NULL,
    data_desligamento DATE NULL,
    motivo_desligamento TEXT,
    FOREIGN KEY (id_candidato) REFERENCES candidato(id),
    FOREIGN KEY (id_pedido) REFERENCES pedido_afiliacao(id)
);

-- 5️⃣ PERFIL, HABILIDADES E INTERESSES (N:N)
CREATE TABLE perfil (
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(100) NOT NULL UNIQUE,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE habilidade (
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(100) NOT NULL UNIQUE,
    categoria VARCHAR(50),
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE interesse (
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(100) NOT NULL UNIQUE,
    area VARCHAR(50),
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- TABELAS ASSOCIATIVAS N:N
CREATE TABLE candidato_perfil (
    id_candidato INT,
    id_perfil INT,
    data_associacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id_candidato, id_perfil),
    FOREIGN KEY (id_candidato) REFERENCES candidato(id) ON DELETE CASCADE,
    FOREIGN KEY (id_perfil) REFERENCES perfil(id) ON DELETE CASCADE
);

CREATE TABLE candidato_habilidade (
    id_candidato INT,
    id_habilidade INT,
    nivel ENUM('BASICO', 'INTERMEDIARIO', 'AVANCADO', 'ESPECIALISTA') DEFAULT 'BASICO',
    data_associacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id_candidato, id_habilidade),
    FOREIGN KEY (id_candidato) REFERENCES candidato(id) ON DELETE CASCADE,
    FOREIGN KEY (id_habilidade) REFERENCES habilidade(id) ON DELETE CASCADE
);

CREATE TABLE candidato_interesse (
    id_candidato INT,
    id_interesse INT,
    data_associacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id_candidato, id_interesse),
    FOREIGN KEY (id_candidato) REFERENCES candidato(id) ON DELETE CASCADE,
    FOREIGN KEY (id_interesse) REFERENCES interesse(id) ON DELETE CASCADE
);

-- 6️⃣ SISTEMA ADMINISTRATIVO
CREATE TABLE administrador_rms (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    ativo BOOLEAN DEFAULT TRUE,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE recomendacao (
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao TEXT NOT NULL,
    tipo ENUM('ONG', 'CAMPANHA', 'VOLUNTARIADO') NOT NULL,
    id_admin INT NOT NULL,
    data_recomendacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('PENDENTE', 'APROVADA', 'REJEITADA') DEFAULT 'PENDENTE',
    FOREIGN KEY (id_admin) REFERENCES administrador_rms(id)
);

CREATE TABLE ong_parceira (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cnpj VARCHAR(18) UNIQUE,
    certidoes_ok BOOLEAN DEFAULT FALSE,
    id_recomendacao INT NOT NULL,
    data_parceria DATE,
    FOREIGN KEY (id_recomendacao) REFERENCES recomendacao(id)
);

CREATE TABLE campanha (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    descricao TEXT,
    id_recomendacao INT NOT NULL,
    data_inicio DATE,
    data_termino DATE,
    status ENUM('PLANEJAMENTO', 'ATIVA', 'CONCLUIDA', 'CANCELADA') DEFAULT 'PLANEJAMENTO',
    FOREIGN KEY (id_recomendacao) REFERENCES recomendacao(id)
);

-- 7️⃣ SISTEMA DE ACESSO E NOTIFICAÇÕES
CREATE TABLE login_senha (
    id INT AUTO_INCREMENT PRIMARY KEY,
    login VARCHAR(50) UNIQUE NOT NULL,
    senha VARCHAR(200) NOT NULL,
    ativo BOOLEAN DEFAULT FALSE,
    id_admin INT NOT NULL,
    ultimo_acesso TIMESTAMP NULL,
    tentativas_login INT DEFAULT 0,
    FOREIGN KEY (id_admin) REFERENCES administrador_rms(id)
);

CREATE TABLE email_notificacao (
    id INT AUTO_INCREMENT PRIMARY KEY,
    assunto VARCHAR(100) NOT NULL,
    mensagem TEXT,
    data_envio TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    enviado BOOLEAN DEFAULT FALSE,
    id_admin INT NOT NULL,
    FOREIGN KEY (id_admin) REFERENCES administrador_rms(id)
);

CREATE TABLE email_validacao (
    id INT AUTO_INCREMENT PRIMARY KEY,
    token VARCHAR(100) UNIQUE NOT NULL,
    data_envio TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    data_expiracao TIMESTAMP NOT NULL,
    utilizado BOOLEAN DEFAULT FALSE,
    id_candidato INT NOT NULL,
    FOREIGN KEY (id_candidato) REFERENCES candidato(id)
);

-- 8️⃣ ÍNDICES PARA MELHOR PERFORMANCE
CREATE INDEX idx_pedido_candidato ON pedido_afiliacao(id_candidato);
CREATE INDEX idx_pedido_status ON pedido_afiliacao(status);
CREATE INDEX idx_avaliacao_pedido ON avaliacao(id_pedido);
CREATE INDEX idx_voluntario_candidato ON voluntario(id_candidato);
CREATE INDEX idx_email_validacao_token ON email_validacao(token);
CREATE INDEX idx_email_validacao_expiracao ON email_validacao(data_expiracao);

-- 9️⃣ INSERÇÃO DE DADOS BÁSICOS
INSERT INTO perfil (descricao) VALUES 
('Voluntário Operacional'),
('Voluntário Administrativo'), 
('Voluntário Especializado'),
('Coordenador de Projetos');

INSERT INTO habilidade (descricao, categoria) VALUES 
('Comunicação', 'Soft Skills'),
('Trabalho em Equipe', 'Soft Skills'),
('Gestão de Projetos', 'Administrativo'),
('Atendimento ao Público', 'Operacional');

INSERT INTO interesse (descricao, area) VALUES 
('Educação', 'Social'),
('Meio Ambiente', 'Ambiental'),
('Assistência Social', 'Social'),
('Saúde', 'Saúde');

INSERT INTO termo_compromisso (titulo, descricao) VALUES 
('Termo de Conduta', 'Regras de comportamento e ética para voluntários'),
('Termo de Privacidade', 'Política de tratamento de dados pessoais');

-- 🔟 VIEWS ÚTEIS
CREATE VIEW view_candidatos_ativos AS
SELECT 
    c.id, c.nome, c.email,
    p.data_inicio, p.ativo
FROM candidato c
JOIN voluntario p ON c.id = p.id_candidato
WHERE p.ativo = TRUE;

CREATE VIEW view_pedidos_pendentes AS
SELECT 
    p.id, p.data, c.nome, c.email,
    p.status, a.nome_entidade
FROM pedido_afiliacao p
JOIN candidato c ON p.id_candidato = c.id
LEFT JOIN afiliacao_entidade a ON p.id_afiliacao_entidade = a.id
WHERE p.status IN ('PENDENTE', 'EM_ANALISE');

-- Mensagem de sucesso
SELECT '🎉 BANCO DE DADOS REDE MAIS SOCIAL CRIADO COM SUCESSO!' AS mensagem;