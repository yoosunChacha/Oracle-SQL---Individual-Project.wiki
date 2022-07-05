#### CONTENTS
#### 1. ER DIAGRAM
#### 2. SEQUENCE
#### 3. INDEXES
#### 4. TRIGGERS
#### 5. PACKAGES
####    a. FUNCTIONS
####    b. PROCEDURES

***



> # Create Table and Insert Values

![image](https://user-images.githubusercontent.com/91989383/177323473-ef30ce28-799f-49dd-9d46-760633114ebc.png)

<p> <b>I created 14 tables.</b> </p>

> # Sequence

 <b>Code:</b>
<p>_Create Sequence airport_id_SEQUENCE START WITH 100 increment by 10 nocache;_</p>

<p>_update airports table with airport_id_SEQUENCE_</p>

<p><b>Before</b></p>
![image](https://user-images.githubusercontent.com/91989383/177324475-7200ab02-5c40-4973-8356-f4dbc9b8bd7e.png)

<b>Code:</b>
<p>_update airports_</p>
_set airport_id = airport_id_SEQUENCE.nextval_
**where airport_code in(airport_code);**
<p><b>After</b></p>
