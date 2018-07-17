// To make the dump
pg_dump -p 5432 -U postgres Foam_auto > Foam_auto.sql

// To load the dump into a new database
createdb -p 5432 -U postgres -T template0 Foam_auto
psql -p 5432 -U postgres Foam_auto < Foam_auto.sql