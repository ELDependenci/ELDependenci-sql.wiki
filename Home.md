ELDependenci-sql wiki!  
---
plugin.yml
```yml
depend: [ELDependenci,eld-sql-plugin]
```

Connect
```java
@Inject
private SQLDataSource sql;

public void someMethod(){
 try(Connection con = sql.getConnection()){

 }catch(SQLException e){
   e.printStackTrace();
 }
}
```
[sql2o](https://www.sql2o.org/)