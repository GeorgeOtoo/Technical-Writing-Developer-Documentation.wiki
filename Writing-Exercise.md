# Customer Verbs

* [Create Customer](#Create-Customer)
* [Delete Customer](#Delete-Customer)
* [Get Customer](#Get-Customer)
* [Get Customer by ID](#Get-Customer-by-ID)
* [Update Customer](#Update-Customer)

---

# Customers
A Customer is any company to which you sell goods and services.

Other Sage Intacct applications use customer information -- not only for record-keeping purposes, but also for printing names and addresses on forms, such as invoices, and determining the shipping address so that sales tax can be computed correctly.

---

## Get Customer <a name="Get-Customer"></a>

### `read`
#### Parameters

  

| Name | Required | Type | Description |
--- | --- | --- | ---
| object | Required | string | Use `CUSTOMER` |
| keys | Required | string | Comma-separated list of customer `RECORDNO` to get |


---

## Get Customer by ID <a name="Get-Customer-by-ID"></a>

### `readByName`

#### Parameters

| Name | Required | Type | Description |
--- | --- | --- | ---
| object | Required | string | Use `CUSTOMER` |
| keys | Required | string | Comma-separated list of customer `CUSTOMERID` to get |

---

## Create Customer <a name="Create-Customer"></a>

### `create`

#### Parameters

| Name | Required | Type | Description |
--- | --- | --- | --- 
| CUSTOMERID | Optional | string | Customer ID to create. Required if the company does not use auto-numbering. |
| NAME | Required | Type | Name |
| STATUS | Optional | string | Status. Use `active` for Active or `inactive` for Inactive (Default: `active`) |
| CUSTTYPE | Optional | string | Customer type ID |
| PARENTID | Optional | string | Parent customer ID |
| TERMNAME | Optional | string | Payment term |
| RESALENO | Optional | string | Resale number |
| CREDITLIMIT | Optional | currency | Credit limit |
| ONHOLD | Optional | boolean | On hold. Use `false` for No, `true` for Yes. (Default: `false`) |
| CONTACTINFO | Optional | object | Primary contact. See `CONTACTINFO` below. |  


<p>&nbsp;</p>

 `CONTACTINFO`  
 
| Name | Required | Type | Description |
--- | --- | --- | --- 
| CONTACTNAME | Optional | string | If left blank, system will create the name as `[NAME]([CUSTOMERID])` |
| COMPANYNAME | Optional | string | Company name |
| TAXABLE | Optional | boolean | Taxable. Use `false` for No, `true` for Yes. (Default: `true`) |
| TAXGROUP | Optional | string | Contact tax group name |
| PREFIX | Optional | string | Prefix |
| FIRSTNAME | Optional | string | First name |
| LASTNAME | Optional | string | Last name |
| INITIAL | Optional | string | Middle name |
| TAXSCHEDULE | Optional | string | You can assign a default tax schedule for a customer contact. When you create an AR transaction, the tax details from the assigned schedule are used as the default for the AR line entry. The tax details can be overridden through the UI. |
| TAXSOLUTIONID | Optional | string | Tax solution. Required if providing Tax Schedule. |
| Optional | string | Primary phone number |
| PHONE2 | Optional | string | Secondary phone number |
| CELLPHONE | Optional | string | Cellular phone number |
| FAX | Optional | string | Fax number |
| EMAIL1 | Optional | string | Primary email address |
| EMAIL2 | Optional | string | Secondary email address |
| URL1 | Optional | string | Primary URL |
| URL2 | Optional | string | Secondary URL |
| MAILADDRESS | Optional | object | Mail address |


<p>&nbsp;</p>

`MAILADDRESS`

  

| Name | Required | Type | Description |
--- | --- | --- | --- 
| ADDRESS1 | Optional | string | Address line 1 |
| ADDRESS2 | Optional | string | Address line 2 |
| CITY | Optional | string | City |
| STATE | Optional | string | State/province |
| ZIP | Optional | string | Zip/postal code |
| COUNTRY | Optional | string | Country |
| ISOCOUNTRYCODE | Optional | string | ISO country code. When ISO country codes are enabled in a company, both `COUNTRY` and `ISOCOUNTRYCODE` must be provided. |

---  

## Update Customer <a name="Update-Customer"></a>

### `update`

#### Parameters

| Name | Required | Type | Description |
--- | --- | --- | ---
| RECORDNO | Optional | integer | Record number of customer to update. Required if not using customer ID. |
| CUSTOMERID | Optional | string | Customer ID. Required if not using `RECORDNO`. |
| NAME | Required | string | Name |
| STATUS | Optional | string | Status. Use `active` for Active or `inactive` for Inactive (Default: `active`) |
| CUSTTYPE | Optional | string | Customer type ID |
| PARENTID | Optional | string | Parent customer ID |
| TERMNAME | Optional | string | Payment term |
| RESALENO | Optional | string | Resale number |
| CREDITLIMIT | Optional | currency | Credit limit |
| ONHOLD | Optional | boolean | On hold. Use `false` for No, `true` for Yes. (Default: `false`) |
| CONTACTINFO | Optional | object | Primary contact. See `CONTACTINFO` below. |


<p>&nbsp;</p>

`CONTACTINFO`

  

| Name | Required | Type | Description |
--- | --- | --- | --- 
| PRINTAS | Required | string | Print as |
| CONTACTNAME | Optional | string | If left blank, system will create the name as `[NAME]([CUSTOMERID])` |
| COMPANYNAME | Optional | string | Company name |
| TAXABLE | Optional | boolean | Taxable. Use `false` for No, `true` for Yes. (Default: `true`) |
| TAXGROUP | Optional | string | Contact tax group name |
| PREFIX | Optional | string | Prefix |
| FIRSTNAME | Optional | string | First name |
| LASTNAME | Optional | string | Last name |
| INITIAL | Optional | string | Middle name |
| TAXSCHEDULE | Optional | string | You can assign a default tax schedule for a customer contact. When you create an AR transaction, the tax details from the assigned schedule are used as the default for the AR line entry. The tax details can be overridden through the UI. |
| TAXSOLUTIONID | Optional | string | Tax solution. Required if providing Tax Schedule. |
| Optional | string | Primary phone number |
| PHONE2 | Optional | string | Secondary phone number |
| CELLPHONE | Optional | string | Cellular phone number |
| FAX | Optional | string | Fax number |
| EMAIL1 | Optional | string | Primary email address |
| EMAIL2 | Optional | string | Secondary email address |
| URL1 | Optional | string | Primary URL |
| URL2 | Optional | string | Secondary URL |
| MAILADDRESS | Optional | object | Mail address |

<p>&nbsp;</p>

`MAILADDRESS`

| Name | Required | Type | Description |
--- | --- | --- | ---
| ADDRESS1 | Optional | string | Address line 1 |
| ADDRESS2 | Optional | string | Address line 2 |
| CITY | Optional | string | City |
| STATE | Optional | string | State/province |
| ZIP | Optional | string | Zip/postal code |
| COUNTRY | Optional | string | Country |
| ISOCOUNTRYCODE | Optional | string | ISO country code. When ISO country codes are enabled in a company, both `COUNTRY` and `ISOCOUNTRYCODE` must be provided. |

---

## Delete Customer <a name="Delete-Customer"></a>

### `delete`

#### Parameters


| Name | Required | Type | Description |
--- | --- | --- | ---
| object | Required | string | Use `CUSTOMER` |
| keys | Required | string | Comma-separated list of customer `RECORDNO` to delete |

---

<!-- I decided to include a table of contents to make it easier to navigate the page  -->
<!-- I did research on how to create tables and this syntax approach rendered it correctly -->

