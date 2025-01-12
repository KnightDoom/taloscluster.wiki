Used for when databases require SU access , for example during restore.

1. Shell into the primary Postgres SQL (recommend using K9s)

```
#if manual
kubectl exec -it <pg-primary> -- bash -n <ns>
```
1. type the following commands
```
psql
\c <db-name>;
\ef 
# recommend copy pasting the current function here
#remove the line the following line
	#NOT pg_authid.rolsuper AND
        #NOT pg_authid.rolreplication AND
#save and exit (wq)

\g  # to create function
\q

```
2. then provide SU access to the required user (use PGAdmin instead tbh)
```
psql
\du+ #to check the users and roles 
alter role <db-user> with superuser;
\q
```
3. Restore /Manipulate DB as required

4. remove Su access (use PG admin here)
```
psql
\du+ #to check the users and roles 
alter role <db-user> with nosuperuser;
\q
```
5. 

```
psql
\c <db-name>;
\ef 
\#recommend copy pasting the current function here
\ #add the line the following lines
	NOT pg_authid.rolsuper AND
        NOT pg_authid.rolreplication AND
\#save and exit (wq)

\g  # to create function
\q
```

