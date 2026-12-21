# SQL-DQL
Build and query relational tables using SQL DQL statements, applying column projection, row selection, NOT NULL, and UNIQUE constraints.


create table products( product_id tinyint not null, namess varchar(20) not null, price smallint not null, category_id tinyint);

 insert into products values ( 11, "face wash", 550, 100),
                             (12, " serum", 499, 101),
							(13, " body lotion", 700,102),
                            (14,"body oil", 1100, 103),
                            (15,"shampoo",2000,104),
                            (16, " conditioner",1899,105); 
							
select namess ,price from products;

select * from products where price > 700;
                            							
 select*from products;
 
 create table categories (category_id tinyint, category_name varchar(20) unique);
 
insert into categories values ( 100, "facecare"),
                               (101,  "daycare"),
                               (102, " bodycare"),
                               (103, "glassyskin"),
                               (104, " haircare"),
                               (105, " hairshine");

SELECT 
    products.namess,
    categories.category_name
FROM products
INNER JOIN categories
ON products.category_id = categories.category_id;
