# REVIEWER
check everything here

DATA BASE QUERY

( CREATE VIEW ( USER JOIN ) )
CREATE VIEW view_employee_details AS
SELECT 
    e.employee_id,
    e.name AS employee_name,
    e.position,
    e.salary,
    d.department_name
FROM 
    employees e
JOIN 
    departments d
ON 
    e.department_id = d.department_id;

    
