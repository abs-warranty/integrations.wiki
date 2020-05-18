# 2020-05-18 Version 2 (v2) Changes:

The API now is called partners and is v2 https://data.absintegrations.com/v2/partners/tirecompany.

## Registrations:
* OrgID is now a Character Type, not Int
* TireCount is now TiresCovered

## Cancellations:
* OrgID is now a Character Type, not IntOrgID is now Char
* OriginalShopID is now ShopID
* OriginalInvoiceNumber is now InvoiceNumber

## Claims:
* OrgID is now a Character Type, not Int
* OriginalShopID is now ShopID
* OriginalInvoiceNumber is now InvoiceNumber
* ShopID is now RepairShopID
* InvoiceNumber is now RepairInvoiceNumber

## Sales:
* OrgID is now a Character Type, not Int

## GET Calls
There is a new GET call, ```registrationstatus``` that returns number of tires claimed against the registration as well as its current status:
* 1 = Active
* 2 = Cancelled
* 3 = No Claims Left
* 4 = Expired
