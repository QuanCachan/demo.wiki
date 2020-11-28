#Data model:

```
Inventory {
    name
}
ZoneDef:8AE3 {
    Name: "8AE3"
}

ProductDef::T001 {
    name: "TV LG Screen"
    unit: "piece"
    book_quantity: 100
}

Package::TV001: {
    RFIDtagId: "123",
    Zone: "ZoneDef:8AE3",
    Items: [
        {
            ProductDef: "ProductDef::T001",
            unit: "piece",
            Quantity: 1
        },
        {
             ProductDef: "ProductDef::T002",
             unit: "kg",
             Quantity: 10
        }
    ]
}

Package::TVBase001: {
    RFIDtagId: "324"
    Zone: "ZoneDef:8AE3",
    Items: [
        {
            ProductDef: "ProductDef::T003"
            Quantity: 103
        },
    ]
} 
```

#API
-----

CRUD ProductDef
- GetProductDef(name) => productDef
- GetProductDef(id) => productDef
- GetProductDef() => [productDef,...]
- CreateProductDef(name) => productDefId
- DeleteProductDef(id) => OK / KO
- UpdateProductDefName(id, name) => OK / KO
-
-

CRUD Inventory
- GetInventory(name) => inventory
- GetInventory(id) => inventory
- GetAllInventory() => [inventory,...]
- CreateInventory(name) => inventoryId
- DeleteInventory(id) => OK / KO
- UpdateInventoryName(id, name) => OK / KO

CRUD Zone
- GetZone(name) => zone
- GetZone(id) => zone
- GetAllZone() => [zone,...]
- CreateZone(name) => zoneId
- DeleteZone(id) => OK / KO
- UpdateZoneName(id, name) => OK / KO
- CreateZone(name) => zoneId
- DeleteZone(zoneid) => OK / KO
- UpdateZone(zoneId, name) => OK / KO

CRUD Package
- CreatePackage(packakge) => packageId
- DeletePackage(packakge) => OK / KO
- UpdatePackageZone(packageId, newZoneId) => OK / KO

- CRUD Package.Items
- SetItemsQuantity(packageId, producDefId, quantity) => OK / KO

//ImportItems to the inventory
- AddItems(packageId, producDefId, quantity) => OK / KO

//ExportItems out of the inventory
- RemoveItems(packageId, producDefId, quantity) => OK / KO + remove book (Delivery)

//Find / Read / GET
- GetLocation(producDefId, 100?)
- GetAvaiability(producDefId, 100?)

## Booking
- SetBook(productRefId, book_quantity) { set book_quantity } //admin only
- AddBook(productRefId, quantity) { add book_quantity }


#FrontEnd UI
-----
Screen 
- ProductDef
- Zone
- Package
- Lookup

---------------------------






