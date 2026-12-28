# Opendata konektory

Skripty získávájí informace o datových sadách z informačních systémů a tvoří z nich výstup kompatibilní s [OFN](https://github.com/opendata-mvcr/otevrene-formalni-normy/tree/master/rozhran%C3%AD-katalog%C5%AF-otev%C5%99en%C3%BDch-dat)


## Ověřování TLS certifikátů

Konektory ověřují TLS certifikáty zdrojů, ze kterých čtou. Pokud zdroj (např. `ENDPOINT` konektoru `katalog`) nemá platný certifikát, nastavuje se výjimka na serveru proměnnou prostředí kontejneru, ne v kódu:

- `NODE_EXTRA_CA_CERTS=/cesta/k/ca.pem` – přidá vlastní certifikační autoritu, ověřování zůstává zapnuté (preferováno),
- `NODE_TLS_REJECT_UNAUTHORIZED=0` – vypne ověřování pro celý proces.
