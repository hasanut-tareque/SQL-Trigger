# SQL-Trigger
Trigger মানে কী?

Trigger মানে হলো কোনো নির্দিষ্ট Event ঘটলে SQL Server স্বয়ংক্রিয়ভাবে (Automatically) কিছু Update, Insert Hoy ।

Structure 
---------
CREATE TRIGGER Trigger_Name

ON Table_Name

AFTER INSERT
AS
BEGIN

    এখানে SQL Code/Logic লিখতে হয়

END



