The following rules must be applied to each entity's information.


### REQ1 - System User Information
 - User name format - [first-letter-of-fname][first-three-letters-of-lname][three-digit-unique-number]
   - e.g. John Doe = JDOE123
 - PIN must be a four-digit numeric value

### REQ2 - Personal Information
 - The following fields must not be empty:
    - First Name
    - Last Name
    - Position
    - Gender
 - The following formats shall be followed:
    - Birthdate must be in YYYY/MM/DD form
    - Birthdate must not be a date later than the current date
    - Gender must either be 'M' or 'F' only
    - Names can only contain letters, hyphens, and periods (sorry Elon Musk)

### REQ3 - Personal ID
 - An entity (Person) may not have a Personal ID
 - If the entity has a Personal ID, the ID type and number fields must not be empty
 - ID Type must only contain alphabet characters
 - ID Number must be alphanumeric and can contain dashes

### REQ4 - Contact Information
 - Email address can be empty
 - Email address must contain an "@" character
 - Phone numbers can be empty
 - Phone number must be an 11 digit numeric string

### REQ5 - Address
 - City/Town and Province must not be empty
 - City/Town, Province, and ZIP can contain alphabet, numbers, spaces, dots, and dashes
 - Address lines can contain alphabet, numbers, spaces, dots, dashes, and commas

### REQ6 - Product
 - All product fields are required (i.e. cannot be empty), except for the product description
 - Stocks must be a positive integer
 - Prices must be a valid number with two decimal places (for cents)
 - Selling price must be greater than or equal to the original price