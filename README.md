**Project OverView -**
This project focuses on analyzing a bookstore database containing Books, Customers, and Orders. Using SQL queries, we explore sales performance, customer behavior, and book inventory trends to generate insights that can guide business decisions.

**Database Schema -**
Books - Book_ID, title, Author, genre, price, Stock

Customers - Customer_id,name, email, phone, city, country

Orders - Order_ID, Customer_ID, Book_ID, quantity, Total_Amount

**Creating the table -**
Drop table if exists Books;
create table Books (
Book_ID SERIAl PRIMARY KEY,
Title Varchar(100),
Author Varchar(100),
Genre Varchar(50),
Published_Year INT,
Price Numeric(10,2),
Stock INT
);

Drop table if exists customers;
create table Customers (
Customer_ID SERIAL PRIMARY KEY,
Name Varchar(100),
Email Varchar(100),
Phone Varchar(15),
City Varchar(50),
Country varchar(150)
);

Drop table if exists Orders;
create table Orders (
Order_ID SERIAL PRIMARY KEY,
Customer_ID INT REFERENCES Customers(Customer_ID),
Book_ID INT References Books(Book_ID),
Order_Date DATE,
Quantity INT,
Total_Amount Numeric(10,2)
);

select * from Books;
select * from Customers;
select * from Orders;

**Importing the Datasets -**
COPY Books(Book_ID, Title, Author,Genre,Published_Year,Price,Stock)
From 'C:\Program Files\PostgreSQL\17\Books.csv' DELIMITER ','
CSV Header;

COPY Customers(Customer_ID,Name,Email,Phone,City,Country)
From 'C:\Program Files\PostgreSQL\17\Customers.csv' DELIMITER ','
CSV Header;

Copy Orders(Order_ID,Customer_Id,Book_ID,Order_Date,Quantity,Total_Amount)
From 'C:\Program Files\PostgreSQL\17\Orders.csv' DELIMITER ','
CSV Header;

**Insights Found -**
--1 select all books with genre 'Fiction'

Select * from Books
where genre ='Fiction'

--2 List all customers from Canada

select * from Customers
where Country='Canada'

--3 Show Orders placed in November 2023

select * from Orders
where Order_Date Between '2023-11-01' and '2023-11-30'

--4 Retreive the total stock of books available

select Sum(Stock) from Books

--5 Find the most expensive book

select * from Books
order by Price desc
limit 1

--6 show all the customers who ordered more than 1 book

select * from Customers
join Orders on Orders.Customer_ID= Customers.Customer_ID
where Orders.quantity >1
order by quantity desc

--7 Retrieve all the orders where total amount exceeds &20

select * from Orders
where Total_Amount > 20

--8 List all genres available inthe books table

select distinct(genre) from Books

--9 Find the book with the lowest stock

select * from Books
order by Stock
limit 1

--10 calculate total amount revenue generated from all orders

select sum(quantity*Total_Amount) 
from Orders

--11 Retrieve the total number of books sold for each genre

select genre,sum(quantity) from Books
join Orders on Orders.Book_ID = Books.Book_ID
group by genre

--12 Find average price of books from fantacy Genre

select Genre,avg(Price)
from Books
group by Genre

--13 List customers who have placed at least 2 orders

select Orders.Customer_ID , Customers.name,Count(Orders.Order_ID) 
from Orders
join Customers on Orders.Customer_ID = Customers.customer_ID
group by Orders.Customer_ID,Customers.name
having Count(Order_ID) >=2

--14 Find the most Frequently ordered book

select o.Book_ID, b.Title, Count(Order_ID) as Order_Count
from orders o
join Books b on b.Book_ID = o.Book_ID
group by o.Book_ID,b.title
Order by Order_Count desc

--15 show the top 3 expensive books of fantacy genre

select Book_id , Title from Books
where Genre= 'Fantasy'
Order by price desc
limit 3

--16 Retreive the total quantity of books sold by each author

select b.Author,sum(o.quantity) as total_quantity
from orders o
join books b on b.book_id=o.book_id
group by  b.author
order by total_quantity desc

--17 list the cities where customers who spent over $30 are located

select distinct c.city , total_amount
from orders o
join customers c on c.customer_id = o.customer_id
where o.total_amount >=30

--18 find the customers who spent the most on orders

select c.name, c.customer_id ,sum(o.total_amount) as total_spent
from orders o 
join customers c on c.customer_id = o.order_id
group by c.customer_id,c.name
order by total_spent desc
