### 다른 package manager 말고 bun을 사용한 이유?
<img width="1075" alt="스크린샷 2025-03-17 16 36 17" src="https://github.com/user-attachments/assets/6c527470-0d2b-4d2b-81a3-354b8e8949c6" />

- bun 공식 홈페이지에서 확인할 수 있듯이 속도면에서 다른 package manager에 비해 빠른 속도이기에 선택하게 되었습니다.
- JavaScript & TypeScript를 위한 새로운 런타임을 기반으로 하고 있고 지원을 하기 때문에 제 프로젝트에 적합하다고 생각했습니다.
- npm과 bun 호환이 되기 때문에 선택하였습니다.

***

### bun 사용방법
```
curl -fsSL https://bun.sh/install | bash
```
- Linux & MacOS 전용

```
powershell -c "irm bun.sh/install.ps1 | iex"
```
- Windows 전용

```
npm install -g bun
```
- bun을 글로벌로 설치해줍니다.

***

### 참고
https://bun.sh/

https://medium.com/@ankitacode11/the-evolution-of-package-managers-npm-yarn-pnpm-and-bun-cf16906ef37e