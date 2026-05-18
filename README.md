-- Criar o banco de dados
CREATE DATABASE cadastro_pessoas;

-- Usar o banco de dados
USE cadastro_pessoas;

-- Criar a tabela de pessoas
CREATE TABLE pessoas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    data_nascimento DATE,
    email VARCHAR(100),
    telefone VARCHAR(20),
    endereco VARCHAR(200),
    data_cadastro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Inserir registros
INSERT INTO pessoas (nome, cpf, data_nascimento, email, telefone, endereco)
VALUES 


-- Consultar registros
SELECT * FROM pessoas;

-- Atualizar registro
UPDATE pessoas
SET telefone = '(11)97777-6666'
WHERE id = 1;

-- Excluir registro
DELETE FROM pessoas
WHERE id = 2;
