# Welcome to the augur-group5 wiki!


***
# Deployment Environment
[ec2 aws instance](ec2-18-216-232-247.us-east-2.compute.amazonaws.com:3333)

# Database Creation Schema


CREATE TABLE IF NOT EXISTS Languages (
    Extension Varchar(6) Not Null,
    LineCount INT Not Null, 
    Users INT Not Null, 
    Ratio Float Not Null
);

CREATE TABLE IF NOT EXISTS Project (
    Contributors Varchar(100),
    LanguagesUsed Varchar(30), 
    SLOC INT
);

CREATE TABLE IF NOT EXISTS Users (
    Username Varchar(30) Not Null,
    RealName Varchar(30), 
    Email Varchar(30), 
    OrgName Varchar(30)
);


***


# Dummy Data


INSERT INTO Languages (Extension, LineCount, Users, Ratio) 
VALUES ("py","18000","12","1500");

INSERT INTO Languages (Extension, LineCount, Users, Ratio) 
VALUES ("js","10000","10","1000");

INSERT INTO Languages (Extension, LineCount, Users, Ratio) 
VALUES ("java","1000","4","250");

INSERT INTO Project (Contributors, LanguagesUsed, SLOC)
VALUES ("James, Cody", "py, js, java", "29000");

INSERT INTO USERS (Username, RealName, Email, OrgName)
VALUES ("HackLord77", "James", "PythonMaster@hotmail.com", "Computers Inc.");

INSERT INTO USERS (Username, RealName, Email, OrgName)
VALUES ("KeyboardCleric", "Cody", "CodysGmail@gmail.com", "Computers Inc.");



[Deployment Environment](https://github.com/computationalmystic/augur-group5/wiki/Deployment-Environment)


[Design Document](https://github.com/computationalmystic/augur-group5/wiki/Design-Document)


[ERD](https://github.com/computationalmystic/augur-group5/wiki/ERD)


[Function Stubs](https://github.com/computationalmystic/augur-group5/wiki/Function-Stubs)


[Use Cases](https://github.com/computationalmystic/augur-group5/wiki/Use-Cases)