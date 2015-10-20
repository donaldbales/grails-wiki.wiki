# My Grails Notes

## Grails Scaffolded Controller to Rails Actions

| Grails           | Rails            | Method |   |   |
|----------------- |------------------|--------|---|---|
| index            | index            | GET    |   |   |
| show             | show             | GET    |   |   |
| create -> save   | new    -> create | GET    |   |   |
| save             | create           | POST   |   |   |
| edit   -> update | edit   -> update | GET    |   |   |
| update           | update           | PUT    |   |   |
| delete           | destroy          | DELETE |   |   |

<pre>
No Relationship (People and Genders)

domain/gogpeople/Genders.groovy:

package gogpeople

class Genders {
    String code
    String description
    Date activeDate = new Date()
    Date inactiveDate = new Date() //Date.parse('9999-12-31')
    
    static constraints = {
        code blank: false
        description blank:false
        activeDate blank: false
        inactiveDate blank: false
    }
    
    // static hasMany = [people : People]
}

domain/gogpeople/People.groovy:

package gogpeople

class People {
    String firstName
    String lastName
    Date birthDate = new Date()
    
    static constraints = {
        firstName blank: false
        lastName blank: false
        birthDate blank: false
        //genderId blank: true
    }
    
    // static belongsTo = [gender : Genders]
}

Hibernate creates two tables: 

gog_dev=# \d
               List of relations
 Schema |        Name        |   Type   | Owner 
--------+--------------------+----------+-------
 public | genders            | table    | don
 public | hibernate_sequence | sequence | don
 public | people             | table    | don
(3 rows)

gog_dev=# \d genders
                 Table "public.genders"
    Column     |            Type             | Modifiers 
---------------+-----------------------------+-----------
 id            | bigint                      | not null
 version       | bigint                      | not null
 active_date   | timestamp without time zone | not null
 code          | character varying(255)      | not null
 description   | character varying(255)      | not null
 inactive_date | timestamp without time zone | not null
Indexes:
    "genders_pkey" PRIMARY KEY, btree (id)

gog_dev=# \d people
                Table "public.people"
   Column   |            Type             | Modifiers 
------------+-----------------------------+-----------
 id         | bigint                      | not null
 version    | bigint                      | not null
 birth_date | timestamp without time zone | not null
 first_name | character varying(255)      | not null
 last_name  | character varying(255)      | not null
Indexes:
    "people_pkey" PRIMARY KEY, btree (id)



Many To One Relationship (People to Genders)

domain/gogpeople/Genders.groovy:

package gogpeople

class Genders {
    String code
    String description
    Date activeDate = new Date()
    Date inactiveDate = new Date() //Date.parse('9999-12-31')
    
    static constraints = {
        code blank: false
        description blank:false
        activeDate blank: false
        inactiveDate blank: false
    }
    
    static hasMany = [people : People]
}

domain/gogpeople/People.groovy:

package gogpeople

class People {
    String firstName
    String lastName
    Date birthDate = new Date()
    
    static constraints = {
        firstName blank: false
        lastName blank: false
        birthDate blank: false
        //genderId blank: true
    }
    
    static belongsTo = [gender : Genders]
}

Hibernate creates two tables: 

gog_dev=# \d
               List of relations
 Schema |        Name        |   Type   | Owner 
--------+--------------------+----------+-------
 public | genders            | table    | don
 public | hibernate_sequence | sequence | don
 public | people             | table    | don
(3 rows)

gog_dev=# \d genders
                 Table "public.genders"
    Column     |            Type             | Modifiers 
---------------+-----------------------------+-----------
 id            | bigint                      | not null
 version       | bigint                      | not null
 active_date   | timestamp without time zone | not null
 code          | character varying(255)      | not null
 description   | character varying(255)      | not null
 inactive_date | timestamp without time zone | not null
Indexes:
    "genders_pkey" PRIMARY KEY, btree (id)
Referenced by:
    TABLE "people" CONSTRAINT "fkc4e2328f744682eb" FOREIGN KEY (gender_id) REFERENCES genders(id)

gog_dev=# \d people
                Table "public.people"
   Column   |            Type             | Modifiers 
------------+-----------------------------+-----------
 id         | bigint                      | not null
 version    | bigint                      | not null
 birth_date | timestamp without time zone | not null
 first_name | character varying(255)      | not null
 gender_id  | bigint                      | not null
 last_name  | character varying(255)      | not null
Indexes:
    "people_pkey" PRIMARY KEY, btree (id)
Foreign-key constraints:
    "fkc4e2328f744682eb" FOREIGN KEY (gender_id) REFERENCES genders(id)



So What Determines The Column Name Prefix?

package gogpeople

class People {
    String firstName
    String lastName
    Date birthDate = new Date()
    
    static constraints = {
        firstName blank: false
        lastName blank: false
        birthDate blank: false
        //genderId blank: true
    }
    
    static belongsTo = [funkola : Genders]
}

The first item in the belongsTo list, in this case funkola:

gog_dev=# \d
               List of relations
 Schema |        Name        |   Type   | Owner 
--------+--------------------+----------+-------
 public | genders            | table    | don
 public | hibernate_sequence | sequence | don
 public | people             | table    | don
(3 rows)

gog_dev=# \d genders
                 Table "public.genders"
    Column     |            Type             | Modifiers 
---------------+-----------------------------+-----------
 id            | bigint                      | not null
 version       | bigint                      | not null
 active_date   | timestamp without time zone | not null
 code          | character varying(255)      | not null
 description   | character varying(255)      | not null
 inactive_date | timestamp without time zone | not null
Indexes:
    "genders_pkey" PRIMARY KEY, btree (id)
Referenced by:
    TABLE "people" CONSTRAINT "fkc4e2328f9fc274" FOREIGN KEY (funkola_id) REFERENCES genders(id)

gog_dev=# \d people
                Table "public.people"
   Column   |            Type             | Modifiers 
------------+-----------------------------+-----------
 id         | bigint                      | not null
 version    | bigint                      | not null
 birth_date | timestamp without time zone | not null
 first_name | character varying(255)      | not null
 funkola_id | bigint                      | not null
 last_name  | character varying(255)      | not null
Indexes:
    "people_pkey" PRIMARY KEY, btree (id)
Foreign-key constraints:
    "fkc4e2328f9fc274" FOREIGN KEY (funkola_id) REFERENCES genders(id)


</pre>