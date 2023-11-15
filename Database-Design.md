## Overview

This wiki document provides an overview of the database design for the NepaApp project. It includes the structure of key tables, relationships, and additional details about each table.

## Tables

### 1. User Table

- **UserId:** Unique identifier for each user (GUID).
- **FirstName:** First name of the user.
- **LastName:** Last name of the user.
- **Email:** Unique email address of the user.
- **PasswordHash:** Hashed password of the user.
- **ProfileImage:** Path or reference to the user's profile image.
- **CreatedAt:** Date and time when the user account was created.
- **ModifiedAt:** Date and time when the user record was last modified.

### 2. User Address Table

- **AddressId:** Unique identifier for each address.
- **UserId:** Reference to the user owning the address.
- **Street:** Street address.
- **City:** City or locality.
- **State:** State or region.
- **ZipCode:** Postal or ZIP code.
- **Country:** Country.
- **Latitude:** Latitude of the address.
- **Longitude:** Longitude of the address.
- **CreatedAt:** Date and time when the address was created.
- **ModifiedAt:** Date and time when the address was last modified.

### 3. Social Media Provider Table

- **ProviderId:** Unique identifier for each social media provider.
- **ProviderName:** Name of the social media provider (e.g., Facebook, Twitter).

### 4. Social Media Accounts Table

- **SocialMediaAccountId:** Unique identifier for each social media account.
- **UserId:** Reference to the user owning the account.
- **ProviderId:** Reference to the social media provider.
- **SocialMediaUserId:** Unique identifier for the user on the social media platform.
- **AccessToken:** Access token provided by the social media platform.
- **CreatedAt:** Date and time when the social media account was created.
- **ModifiedAt:** Date and time when the social media account was last modified.

### 5. User Roles Table

- **RoleId:** Unique identifier for each user role.
- **RoleName:** Name of the user role (e.g., SuperAdmin, Admin, Customer).

### 6. User and Roles Mapping Table

- **UserId:** Reference to the user.
- **RoleId:** Reference to the user role.
- **CreatedAt:** Date and time when the mapping was created.

### 7. Meter Table

- **MeterId (Primary Key):** Unique identifier for each meter.
- **MeterNumber (Unique):** Unique identifier for each meter.
- **DateCreated:** Date and time when the meter was created.
- **Status (Default: 'Inactive'):** Status of the meter.
- **UserId (Foreign Key):** Reference to the user.
- **MeterAddressId (Foreign Key):** Reference to the meter address.
- **CreatedAt:** Date and time when the meter was created.
- **ModifiedAt:** Date and time when the meter was last modified.

### 8. Meter Address Table

- **MeterAddressId (Primary Key):** Unique identifier for each meter address.
- **Street:** Street address of the meter.
- **City:** City of the meter.
- **State:** State of the meter.
- **ZipCode:** Zip code of the meter.
- **Country:** Country of the meter.
- **CreatedAt:** Date and time when the meter address was created.
- **ModifiedAt:** Date and time when the meter address was last modified.

### 9. Default Meter Unit Price Table

- **DefaultMeterUnitPriceId (Primary Key):** Unique identifier for each default meter unit price.
- **PricePerUnit:** Default price for one unit of electricity.
- **CreatedAt:** Date and time when the default meter unit price was created.
- **ModifiedAt:** Date and time when the default meter unit price was last modified.

### 10. Meter Unit Price Table

- **MeterUnitPriceId (Primary Key):** Unique identifier for each meter unit price.
- **MeterId (Foreign Key, Unique):** Reference to the meter, ensuring one-to-one relationship.
- **DefaultPrice:** Flag indicating whether the price is the default or custom.
- **PricePerUnit:** Price for one unit of electricity.
- **EffectiveDate:** Date when the price becomes effective.
- **CreatedAt:** Date and time when the meter unit price was created.
- **ModifiedAt:** Date and time when the meter unit price was last modified.

## Relationships

- The `User` table is related to the `UserAddress` table by the `UserId` foreign key.
- The `User` table is related to the `SocialMediaAccount` table by the `UserId` foreign key.
- The `SocialMediaAccount` table is related to the `SocialMediaProvider` table by the `ProviderId` foreign key.
- The `UserRolesMapping` table establishes a many-to-many relationship between the `User` and `UserRoles` tables.

## Additional Considerations

- The `CreatedAt` and `ModifiedAt` columns in each table provide timestamps for record creation and modification.
- The use of GUIDs for `UserId` ensures uniqueness across the user table.