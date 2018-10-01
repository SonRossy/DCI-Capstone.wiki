** In order to implement this code on your local device, goin into "edit" mode and copy from there. Create each table one by one**

create database dci;

use dci;

create table customer_info (
	c_id int auto_increment primary key,
	first_name varchar(20) not null,
	middle_name varchar(20),
	last_name varchar(20) not null,
	date_of_birth varchar(10),
	SSN int(9),
	app_date datetime default current_timestamp,
	delete_acc_date datetime default current_timestamp,
	active tinyint default 1, -- 0 = inactive, 1 = active
	email varchar(25) not null,
	password varchar(45) not null,
	street_address varchar(25),
	apt_number smallint,
	city varchar(20) ,
	state varchar(2),
	zip_code int(5),
	country varchar(20),
	phone varchar(10) ,
	mobile varchar(10),
	secondary_address varchar(50)
);


create table customer_status (
	cs_id int auto_increment primary key,
	ethnicity tinyint, -- 0= Prefer not to Say,1=White, 2=Black or African American,3=Hispanic/Latino,4=Asian,5=Native American
	gender tinyint, -- 1 = male, 2 = female, 3 = prefer not to say
	veteran tinyint, -- 0= No , 1 = Yes
	disability tinyint, -- 0= No,1=Yes
	citizenship tinyint, -- 0= Not a citizen, 1= Citizen
	immigration tinyint, -- 0=N/A, 1= Resident/Greencard,2= Visitor, 3= Student(F1/F2)
	marital_status tinyint , -- 0= Single,1=Married,2=Divorced,3= Complicated
	coverage_type tinyint,
	number_of_dependents tinyint,
	c_id int
);

alter table customer_status add foreign key(c_id)
references customer_info(c_id) on delete set null;

create table customer_employment (
	e_id int auto_increment primary key,
	company_name varchar(30),
	profession varchar(20),
	annual_income tinyint, -- 0 = N/A,1=Less than 32k,2=Greater than 32K and less than 85K,3=Above 85k
	fed_tax_id int(9),
	c_id int 
);

alter table customer_employment  add foreign key(c_id)
references customer_info(c_id) on delete set null;


insert into customer_info(first_name, last_name, date_of_birth, email,password) 
	values('Hugo', 'Herrera', '1997-0 4-17', 'sondorvil@gmail.com','1234567');

insert into customer_status (c_id) values((select c_id from customer_info where email like "sondorvil@gmail.com"));

insert into customer_employment (c_id) values((select c_id from customer_info where email like "sondorvil@gmail.com"));