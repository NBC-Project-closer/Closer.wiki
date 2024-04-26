# xml setting 관련 오류
>> 이유

기존 위젯들을 xml에 첨부할 때 세부 아이템들 설정이 단순 xml 설정으로 변하지 않았다

>> 해결책

AndoridManifest.xml 파일에서 android:theme에 해당하는 name을 찾아 해당 부분이 선언된 style 부분을 찾아 안에 아이템 속성으로 색상 변경을 하였더니 문제 해결