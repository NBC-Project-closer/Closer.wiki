# IllegalArgumentException

### 오류 
Targeting S+ (version 31 and above) requires that one of FLAG_IMMUTABLE or FLAG_MUTABLE be specified when creating a PendingIntent.

### 이유
Notification 기능 구현 중 PendingIntent을 사용했는데 PendingIntent를 생성할 때 FLAG_IMMUTABLE 또는 FLAG_MUTABLE 중 하나를 지정해야 하는 요구사항을 충족하지 못해 발생하였다.

### 해결
PendingIntent를 생성할 때 FLAG_MUTABLE 태그를 사용하여 구현