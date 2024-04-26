# The requested URL returned error 403

### 오류 

remote: Permission to NBC-Project-closer/Closer.git denied to catandbutler.
fatal: unable to access 'https://github.com/NBC-Project-closer/Closer.git/': The requested URL returned error: 403

### 이유

레포지토리 주소에 접근 권한이 없을 경우 발생

### 해결 과정

토큰 재등록 → 실패

원격 저장소 재등록 → 실패

android에 git 등록 잘못 되었나 확인 → 잘되어 있음

자체 기능을 통한 강제 push → 로그인 하라는 창이 떠서 로그인 후 push 성공  확인차 terminer에서 push 실패 

자격증명 비밀번호 값을 다르게 잡아놓아서 로그인 오류

제어판 -> 사용자 계정 -> 자격증명 관리자 일반자격증명 -> 깃 자격증명 편집 비밀번호값 재설정 -> 문제 해결