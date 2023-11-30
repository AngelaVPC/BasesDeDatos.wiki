# EJERCICIOS SEGUNDO CICLO (31-80):

31.	SELECT * FROM AutoPLSQL; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/afb86cd7-3ce7-422b-b3e9-f1d371409f4a)

32.	SELECT * FROM AlquilerPLSQL; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/bf993b6f-6967-4205-8198-a1455b81b1e3)

33.	SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/26303b27-c69a-490e-a2f5-598c40acc6ff)

34.	SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/fc9759fe-f3b1-4df0-954d-02fb90d5c1b9)

35.	SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/def89235-d36a-4210-ae5d-941756341892)

36.	SELECT * FROM AlquilerPLSQL WHERE id_auto = 1; 

37.	SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;
  
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/c3d41ff5-86ff-4f82-ba7a-700daa0752b2)

38.	SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/94fbb89d-d7e2-4a0e-b2e5-28ccb87d321d)

39.	SELECT COUNT(*) FROM AlquilerPLSQL;
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/85b95afb-5d1f-4766-a40c-492bbbfab990)

40.	SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/6912781a-9614-4d7b-aa12-c6923ecadd44)

41.	SELECT a.marca, a.modelo FROM AutoPLSQL a
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/da5f4c43-dee3-46b9-99ec-c18a0b02e4f1)

42.	JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHER al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/6f4ebab1-6c9b-4f57-8c2c-4fc72ced317b)

43.	SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/9061fa66-034f-4d86-a76b-c3ff8709a202)

44.	SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/993e4bb0-debd-419b-bb3a-f5eb02e126aa)

45.	SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/61263588-1c4d-4754-b220-746592e55e06)

46.	SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/0a3c2e8d-386d-417e-9e33-5be598d2687d)

47.	SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/e5cda3b1-66ac-42a3-a078-6dfa04d58811)

48.	SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/9282ce2a-963d-4f63-864e-0594408b8d80)

49.	SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/5969aef7-0a85-47aa-ae5a-701493e51d3f)

50.  SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/b018bd36-1c1d-46fc-a2ff-2d5bef15b16e)

EJERCICIOS TERCER CICLO (81-90):

●	CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central'; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/f18c1d6d-6444-4d8f-80af-92f61aa118f1)

●	CREATE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27'; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/0527e4bc-7ded-4c36-ba50-4c3f80c9efd7)

●	CREATE VIEW vista_alquileres_mas_7dias AS SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/a1950f33-0c28-45df-8d92-9169c06e9df7)

●	CREATE VIEW vista_clientes_mas_alquileres AS SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC;
  
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/3eb1fec3-e85d-4518-93c7-f7815ec82500)

●	CREATE VIEW vista_autos_mas_alquileres AS SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC; 

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/14bdafa2-2a23-4b8e-a167-67150a004e9f)

●	CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC; 
 
●	CREATE VIEW vista_meses_mas_alquileres AS SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/5c382601-0e3c-40b4-94a0-4741007d92a7)

●	CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/4f9c5e58-5e10-40dc-9b10-3b5687eabed3)

●	CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC; 
 
![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/21b0dafd-c5ba-4f20-8129-8393efc851e1)

●	CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/c971b07f-444e-4e8f-8373-7f6b06ffabf2)

EJERCICIOS TERCER CICLO (91-100):
CREATE TRIGGER trg_insert_auto
BEFORE INSERT ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles + 1
  WHERE id_auto = NEW.id_auto;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/6668b6ba-2d8f-48e6-b5bf-afa4fc1b7e83)

CREATE TRIGGER trg_delete_auto
BEFORE DELETE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles - 1
  WHERE id_auto = OLD.id_auto;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/25309d08-4eca-413e-ba07-6b6e244ce333)

CREATE TRIGGER trg_update_auto
BEFORE UPDATE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  IF NEW.numero_disponibles != OLD.numero_disponibles THEN
    UPDATE AutoPLSQL
      SET numero_disponibles = NEW.numero_disponibles
      WHERE id_auto = NEW.id_auto;
  END IF;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/b5094b67-dfba-4e53-99e0-19f1432a4c9c)

CREATE TRIGGER trg_insert_cliente
BEFORE INSERT ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes + 1;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/718631c1-aac1-4de0-b2b2-dd8f05211162)

CREATE TRIGGER trg_delete_cliente
BEFORE DELETE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes - 1;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/0f565dc6-e231-4246-b2c4-e75f415b3b64)

CREATE TRIGGER trg_update_cliente
BEFORE UPDATE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  IF NEW.numero_alquileres != OLD.numero_alquileres THEN
    UPDATE ClientePLSQL
      SET numero_alquileres = NEW.numero_alquileres
      WHERE id_cliente = NEW.id_cliente;
  END IF;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/f5277e28-ed00-4c32-80a1-1f58076bad94)

CREATE PROCEDURE proc_calcular_precio_alquiler
(
  IN id_alquiler INT,
  IN id_auto INT,
  IN fecha_inicio DATE,
  IN fecha_fin DATE
)
AS
BEGIN
  -- Calcular el precio del alquiler
  DECLARE
    precio_base NUMERIC(10, 2);
    dias_alquiler INT;
  BEGIN
    precio_base := (SELECT precio FROM AutoPLSQL WHERE id_auto = id_auto);
    dias_alquiler := (fecha_fin - fecha_inicio) + 1;
    SET NEW.precio = precio_base * dias_alquiler;
  END;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/8f3a5ae5-d871-426a-a84a-47e91d979775)

CREATE PROCEDURE proc_listar_alquileres_cliente
(
  IN id_cliente INT
)
AS
BEGIN
  -- Listar los alquileres del cliente
  SELECT *
  FROM AlquilerPLSQL
  WHERE id_cliente = id_cliente;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/f65fd184-8d57-44a7-9e0e-de05121c34e1)

CREATE PROCEDURE proc_listar_autos_sucursal
(
  IN id_sucursal INT
)
AS
BEGIN
  -- Listar los autos de la sucursal
  SELECT *
  FROM AutoPLSQL
  WHERE id_sucursal = id_sucursal;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/ec8b6fde-ac21-4044-8127-eda61fcf9d69)

CREATE PROCEDURE proc_agregar_auto
(
  IN marca VARCHAR(255),
  IN modelo VARCHAR(255),
  IN ano INT,
  IN numero_disponibles INT
)
AS
BEGIN
  -- Insertar un nuevo auto
  INSERT INTO AutoPLSQL (marca, modelo, ano, numero_disponibles)
  VALUES (marca, modelo, ano, numero_disponibles);
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/8568319c-9f0b-4fcb-8ef0-c764608623f0)

CREATE PROCEDURE proc_eliminar_auto
(
  IN id_auto INT
)
AS
BEGIN
  -- Eliminar un auto
  DELETE FROM AutoPLSQL
  WHERE id_auto = id_auto;
END;

![image](https://github.com/AngelaVPC/BasesDeDatos/assets/137360893/b34bd286-2376-45e1-a4d0-7e345db37147)
