# Atividade-01---Stored-Procedures
**Aluna:** Thayná Batista da Silva  
**Atividade:** Stored Procedures - IN / OUT / INOUT

### O que cada procedure faz:
- **IN:** recebe um nome e dá "Olá" + o nome
- **OUT:** conta quantas letras tem a palavra "BancoDados" e retorna
- **INOUT:** recebe um número, dobra ele e devolve

### Como testar:
1. Execute o script todo no MySQL
2. As chamadas já estão no final

---

## 📄 CÓDIGO

```sql
-- ===========================================================
--- ATIVIDADE STORED PROCEDURES - THAYNÁ BATTISTA DA SILVA ---
-- ===========================================================

-- 1. PARÂMETRO DE ENTRADA (IN)
DELIMITER $$
CREATE PROCEDURE saudacao(IN nome VARCHAR(50))
BEGIN
    SELECT CONCAT('Olá, ', nome, '!') AS mensagem;
END $$
DELIMITER ;

-- 2. PARÂMETRO DE SAÍDA (OUT)
DELIMITER $$
CREATE PROCEDURE contar_letras(OUT resultado INT)
BEGIN
    SET resultado = LENGTH('BancoDados');
END $$
DELIMITER ;

-- 3. PARÂMETRO DE ENTRADA E SAÍDA (INOUT)
DELIMITER $$
CREATE PROCEDURE dobrar(INOUT valor INT)
BEGIN
    SET valor = valor * 2;
END $$
DELIMITER ;

-- =====================================
-- TESTES
-- =====================================

CALL saudacao('Thayná');

CALL contar_letras(@total);
SELECT @total AS total_letras;

SET @num = 5;
CALL dobrar(@num);
SELECT @num AS valor_dobrado;
```

---

## 🎯 Resultado esperado:
- `Olá, Thayná!`
- `10` (BancoDados tem 10 letras)
- `10` (5 dobrado = 10)
