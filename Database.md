### BaseEntity
- UUID

### User extends BaseEntity
- String username (not null, unique, min 6, max 30)
- String password (not null, min 8, max 30)
- String email (not null, unique)
- String firstName (min 2, max 30)
- String lastName (min 2, max 30)
- Phone
- List<UserType> userType
- LocalDateTime registerDateTime
- LocalDateTime lastLoginDateTime
- SocialMedia (OneToOne)
- List<Achievements>
- LanguagesSupport
- boolean isActive (default false)
- boolean isDeleted (softDelete) (default false)

### Phone extends BaseEntity
- String code
- String phone

### UserType
- USER
- BUSINESS_OWNER
- BARBER

### SocialMedia extends BaseEntity
- String facebookUrl
- String instagramUrl
- String tiktokUrl
- String otherUrls

### Achievements extends BaseEntity
- AchievementType
- String issuedBy (not null)
- Date (not null)
- Description
- LocalDateTime creationDateTime

### AchievementType
- CERTIFICATION
- TRAINING
- AWARD

### Studio extends BaseEntity
- List<User> owners
- List<User> employees
- String description
- Address Location
- WorkingHours
- List<Phone>
- List<ServiceType>
- StudioRating (default 0)
- boolean isDeleted (softDelete) (default false)
- String languagesSupport

### Address extends BaseEntity
- String city
- String street
- String number

### Appointment extends BaseEntity
- Studio
- User client (not null)
- User barber (not null)
- LocalDateTime startDateTime
- LocalDateTime endDateTime
- Notes
- ServiceType (not null)
- LocalDateTime creationDateTime

### ServiceType extends BaseEntity
- BigDecimal price (not null)
- String name (not null)
- String description
##### Users can rate once up to 48 hours after appointment

### StudioRating extends BaseEntity
- Studio(ManyToOne) (not null)
- User(ManyToOne) (not null)
- Rating(1-5) (not null)
- String comment
- LocalDateTime creationDateTime
##### Users can rate once up to 48 hours after appointment

### BarberRating(only for users with userType == BARBER) extends BaseEntity
- User(ManyToOne) (not null)
- User(ManyToOne) (not null)
- int rating(1-5) (not null)
- String comment
- LocalDateTime creationDateTime

### Pictures extends BaseEntity
- PictureType (not null)
- String pictureURL(Google docs, Cloudinary, etc) (not null)
- User uploader (not null)
- LocalDateTime uploadedDateTime

### PictureType
- USER_PROFILE_PICTURE
- STUDIO_PROFILE_PICTURE
- GALERY_PICTURE