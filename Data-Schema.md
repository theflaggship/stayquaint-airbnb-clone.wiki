# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | sting      | not null     |
| username        | string     | not null     |
| hashedPassword  | string     | not null     |
* username : Unique : true
* email : Unique : true 

# Lodgings
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|     name     |            string             |   not null   |
|   addressId  |            integer            |  not null,FK |
|    userId    |            integer            |  not null,FK |
|  description |             text              |   not null   |
|    price     |            decimal            |   not null   |
|   reviewId   |            integer            |  not null,FK |
|  categoryId  |            integer            |  not null,FK |
|    imgUrl    |             text              |   not null   |
|  breakfast   |            boolean            |   not null   |
|     pool     |            boolean            |   not null   |
|     wifi     |            boolean            |   not null   |
* addressId references Addresses
* userId references Users
* reviewId references Reviews
* categoryId references Categories

# Addresses
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|   lodgingId  |            integer            |  not null,FK |
|addressLineOne|            string             |   not null   |
|addressLineTwo|            string             |   not null   |
|    city      |            string             |   not null   |
|    state     |            string             |   not null   |
|  postalCode  |            integer            |   not null   |
|    country   |            string             |   not null   |
* lodgingId references Lodgings

# Bookings
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|    userId    |            integer            |  not null,FK |
|   lodgingId  |            integer            |  not null,FK |
|   dateStart  |            integer            |  not null    |
|    dateEnd   |            integer            |  not null    |
* userId references Users
* lodgingId references Lodgings

# Categories
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|     type     |            integer            |  not null    |

# Images
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|    imgUrl    |             text              |  not null    |
|   lodgingId  |            integer            |  not null,FK |
* lodgingId references Lodgings

# Reviews
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|      id      |            integer            |  not null,PK |
|    userId    |            integer            |  not null.FK |
|   lodgingId  |            integer            |  not null.FK |
|    rating    |            integer            |  not null    |
|   comment    |            string             |  not null    |
* userId references Users
* lodgingId references Lodgings