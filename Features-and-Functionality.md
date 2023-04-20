This page covers the features and functionality of the ecommerce application and assumes the project is already ready to run.

## Content
- [Web UI](#Web-UI)
- [Swagger UI](#Swagger-UI)
- [Feature List](#Feature-List)
- [All applications and services](#All-applications-and-services)

# Web Ui
The Web ui is build in a seperate project that can be found [here](https://github.com/fredyyy998/ecommerce-frontend). That project is not necessary.

// TBD add some text how to use and where to find the main feature.

# Swagger UI

Each service automatically creates a Swagger UI. You should find the Swagger UI page for each service at `<serviceUrl>/swagger/index.html`. The Swagger UI allowes you test the services Web API Endpoints.

![image](https://user-images.githubusercontent.com/52490308/233374227-750f696b-44f2-4f4e-abb4-e07372b4e435.png)

To test the Endpoints:
1. Click on `/api/authentication/register`
2. Click `Try it out`
3. _Optionally_ change the POST body data
4. Click `Execute`

Then swagger makes a request to the endpoint and you should see a similar result like the following. There you can see the response.

![image](https://user-images.githubusercontent.com/52490308/233375964-f167e153-3f73-4405-bfa8-52fef8a50f52.png)


Find further informations about swagger [here](https://swagger.io/)

# Feature List


| Feature | Service | Endpoint | Frontend Url|
|---------|---------|----------|-------------|
| Customer registers new account | Account Service | POST /api/Authentication/register| TBD |
| Customer loggs into Account | Account Service | POST/api/Authentication/login | TBD |
| Customer views profile data | Account Service | GET /api/CustomerProfile |TBD |
| Customer edits Profile data | Account Service | PUT /api/CustomerProfile | TBD |
| Customer deletes Profile/Account | Account Service |  DELETE /api/CustomerProfile | TBD |
| Customer searches for products | Inventory Service | GET /api/Products | TBD |
| Customer views single product | Inventory Service | TBD | TBD |
| Customer adds product to cart| Shopping Cart Service | PUT /api/ShoppingCart/items/{productId} | TBD |
| Customer removes product from cart | Shopping Cart Service | DELETE /api/ShoppingCart/{productId} | TBD |
| Customer view cart | Shopping Cart Service | GET /api/ShoppingCart | TBD |
| Customer checks out cart | Shopping Cart Service | PATCH /api/ShoppingCart/state/ckeckout |
| Admin edit product informations | Inventory Service | PATCH /api/ProductManagement/{id} | TBD |



// TBD how to access each feature

6. Kunde packt Produkt in Warenkorb
	-   Produkt im Lager reserviert
7. Kunde erhöht Anzahl im Warenkorb
8. Kunde löscht Produkt aus Warenkorb
9. Kunde lässt den Warenkorb anzeigen
10.  Kunde kauft Inhalt des Warenkorbs
11.  Kunde gibt Zahlungsdaten ein (oder lädt aus dem Profil)
12.  Kunde gibt Addressdaten ein (oder lädt aus dem Profil)
13.  Kunde bestätigt Kauf zu den gewählten Bedingungen
	-   dann Auftrag ans Fulfillment, Ware zu verpacken und Nachricht an Logistik-Partner, Ausbuchen aus Lager
14.  Kunde wartet zu lange, Timeout im Warenkorb
	-   Reservierung wird zurückgenommen
15.  Sachbearbeiter kontrolliert Umsatzzahlen
16.  Sachbearbeiter kontrolliert Bestände im Lager und
	-   bestellt nach / reduziert / erhöht Bestände
17.  Sachbearbeiter fügt neues Produkt hinzu
	-   ändert / löscht

# All applications and services
