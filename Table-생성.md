CREATE TABLE restaurant( restaurant_id INT NOT NULL AUTO_INCREMENT, restaurant_name varchar(60) NOT NULL, gu VARCHAR(60) NOT NULL, restaurant_type VARCHAR(60) NOT NULL, hot_place VARCHAR(60), PRIMARY KEY(restaurant_id) );

CREATE TABLE restaurant_info( restaurant_id INT NOT NULL, restaurant_address varchar(100) NOT NULL, number_of_review int, star double, PRIMARY KEY(restaurant_id), FOREIGN KEY (restaurant_id) REFERENCES restaurant(restaurant_id) ON DELETE CASCADE );

CREATE TABLE recommend( restaurant_id INT NOT NULL, option_age VARCHAR(60) NOT NULL, option_price VARCHAR(60) NOT NULL, option_mood VARCHAR(60) NOT NULL, PRIMARY KEY(restaurant_id),FOREIGN KEY (restaurant_id) REFERENCES restaurant(restaurant_id) ON DELETE CASCADE  );

CREATE TABLE broadcasting_restaurant(restaurant_id INT NOT NULL, program VARCHAR(60) NOT NULL, PRIMARY KEY(restaurant_id),FOREIGN KEY (restaurant_id) REFERENCES restaurant(restaurant_id) ON DELETE CASCADE);

alter table recommend default character set utf8 collate utf8_general_ci;
alter table broadcasting_restaurant default character set utf8 collate utf8_general_ci;

CREATE TABLE member( member_id VARCHAR(15) NOT NULL, member_pw VARCHAR(20) NOT NULL, email VARCHAR(30) NOT NULL, PRIMARY KEY(member_id));



CREATE TABLE mylist(
mylist_id INT NOT NULL AUTO_INCREMENT,
member_id varchar(15) NOT NULL,
restaurant_id INT NOT NULL, 
PRIMARY KEY(mylist_id),
FOREIGN KEY (member_id) REFERENCES member(member_id) ON DELETE CASCADE,
FOREIGN KEY (restaurant_id) REFERENCES restaurant(restaurant_id) ON DELETE CASCADE
);


CREATE TABLE review_list( review_number INT NOT NULL AUTO_INCREMENT,
restaurant_id INT NOT NULL,
member_id varchar(15) NOT NULL,
review varchar(300) NOT NULL,
PRIMARY KEY (review_number),
FOREIGN KEY (member_id) REFERENCES member(member_id) ON DELETE CASCADE,
FOREIGN KEY (restaurant_id) REFERENCES restaurant(restaurant_id) ON DELETE CASCADE );