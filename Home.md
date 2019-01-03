# Mikrostoritev uporabniski profil.

## Opis
Mikrostoritev uporabniski profil vključuje podatke o uporabnikih, ki imajo v lasti posamezne albume in pripadajoče slike. Mikrostoritev deluje samo v povezavi s ostalima mikrostoritvama.

### **Za delovanje mikrostoritve je potrebna podatkovna baza:**
docker run -d --name slika -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=uporabnik -p 5431:5432 postgres:10.5

## Travis ci 
Narejena je Travis Ci zvezna integracija za avtomatski "build" aplikacije in kreiranje docker slike, ki je nato objavljena na portalu Docker Hub.