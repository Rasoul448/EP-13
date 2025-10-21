import mysql.connector
db=mysql.connector.connect(
         host="localhost",
         user="root",
         password="",
         database="account"
)
# print(db.is_connected())
mycur=db.cursor()
# mycur.execute("create database account")
# mycur.execute("show databases")
# for row in mycur:
#     print(row)
# mycur.execute("create table infopage(fname VARCHAR(20),lname VARCHAR(50))")
mycur.execute("insert into infopage(fname,lname)values('Rasoul','badalabadi')")
db.commit()

