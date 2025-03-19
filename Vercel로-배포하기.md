https://vercel.com/ 에 접속하여 로그인 해줍니다.

<img width="1440" alt="스크린샷 2025-03-19 23 07 01" src="https://github.com/user-attachments/assets/9e671559-d407-4c7c-9a5b-66754c1cbd95" />

- Add New... 버튼을 클릭하여 Project를 클릭합니다.

<img width="1440" alt="스크린샷 2025-03-19 23 08 16" src="https://github.com/user-attachments/assets/15f29251-0371-4fb1-b2a2-7733c367f06a" />

- 해당 프로젝트를 import를 눌러주시고 Deploy로 배포합니다.

<img width="1440" alt="스크린샷 2025-03-19 23 09 18" src="https://github.com/user-attachments/assets/a6519630-d713-422c-9b44-2bf8c87e6ccb" />

- 환경 변수(API KEY 등..)를 넣어주기 위해서 Settings -> Environment Variables 으로 들어가면 환경 변수를 넣을 수 있는 Key, Value 값이 있습니다.

```
VITE_NAVER_MAP_CLIENT_ID= Naver MAP CLIENT ID 입력
VITE_SUPABASE_URL= Supabase URL 입력
VITE_SUPABASE_API_KEY= Supabase API KEY 입력
VITE_KAKAO_API_KEY = Kakao API KEY 입력
```

- 우리의 환경 변수명과 같을 수 있도록 합니다. (예시 VITE_NAVER_MAP_CLIENT_ID(Key) Naver MAP CLIENT ID 입력(Value))

### 환경 변수를 입력하고 저장하면 꼭 다시 배포해줘야합니다.