User
UUID
Username
Password
Email
First name
Last name
Phone
UserType userType
LocalDateTime registerDateTime
LocalDateTime lastLoginDateTime
isDeleted softDelete
SocialMedia
List<Achievements>
LanguagesSupport

UserType
USER
BUSINESS_OWNER
BARBER

SocialMedia
UUID
String facebookUrl
String instagramUrl
String tiktokUrl
List<String> otherUrls

Achievements
UUID
AchievementType
String issuedBy
Date
Description
LocalDateTime creationDateTime

AchievementType
CERTIFICATION
TRAINING
AWARD

Saloon
UUID
List<User> owners
List<User> employees
Description
Location
WorkingHours
List<ContactPhones>
List<ServiceType>
SaloonRating
isDeleted softDelete
LanguagesSupport

Event
UUID
Saloon
User client
User barber
LocalDateTime startDateTime
LocalDateTime endDateTime
Notes
ServiceType
LocalDateTime creationDateTime

ServiceType
UUID
Price
Name
Description

 Users can rate once up to 48 hours after appointment
SaloonRating
UUID
Saloon(ManyToOne)
User(ManyToOne)
Rating(1-5)

 Users can rate once up to 48 hours after appointment
BarberRating(only for users with userType == BARBER)
UUID
User(ManyToOne)
User(ManyToOne)
Rating(1-5)

Pictures
UUID
PictureType
PictureURL(Google docs, Cloudinary, etc)
User uploader
LocalDateTime uploadedDateTime

PictureType
USER_PROFILE_PICTURE
SALOON_PROFILE_PICTURE
GALERY_PICTURE