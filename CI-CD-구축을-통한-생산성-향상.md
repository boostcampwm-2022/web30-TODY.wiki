💡 통합과 배포를 용이하게 하기 위해서 프로젝트 초기에 **GitHub Actions**를 활용한 **CI/CD** 파이프라인을 구축했습니다. CI를 통해 조기에 오류를 포착할 수 있었고, CD를 통해 재빠른 수동 테스트와 버그 수정을 할 수 있었습니다.

# CI/CD 구축

![cd1](https://user-images.githubusercontent.com/109154976/205949125-c9aa7fea-a7cc-4575-ace3-4e7f1f36b38e.jpg)

# CI(Continuous Integration) 구축

- CI란?
    - 지속적 통합
    - CI를 성공적으로 구현할 경우 애플리케이션에 대한 새로운 코드 변경 사항이 정기적으로 빌드 및 테스트되어 공유 리포지토리에 통합된다.
    - 여러 명의 개발자가 동시에 애플리케이션 개발과 관련된 코드 작업을 할 경우 서로 충돌할 수 있는 문제를 해결한다.

## 목표

- 깃브랜치 지속적 통합을 위한 테스트 프로세스 자동화
    - 어떤 테스트 : 린트 테스트(eslint), 유닛 테스트(jest), 빌드(컴파일타임 에러 - typescript 등)
- main/develop 브랜치에 pull request를 보냈을 때 린트 테스트, 유닛 테스트, 빌드를 실행한다.
- frontend와 backend CI를 별도로 구축한다.
- ~~테스트 미통과시 브랜치에의 merge를 비허용한다.~~
    - 배제 이유
        - github branches protection rule에 각각 따로 적용되어있는 ci test check 둘 다 넣는다면, frontend 수정만 있을 때, frontend ci만 진행하고, backend ci는 진행하지 않는다. 하지만 protection rule에 frontend ci와 backend ci가 둘 다 진행되고 success가 되어야 merge possible이 뜨기 때문에, 오히려 보기에 좋지 않다.
        
![1](https://user-images.githubusercontent.com/109154976/205949960-31b411a8-3dcd-4832-a68e-5dce16d71a94.jpg)
![2](https://user-images.githubusercontent.com/109154976/205949977-28470f7d-1a9d-4880-bb04-8c5b38c87b7d.jpg)
        

## 방법

- 툴 : GitHub Actions
- 레포의 .github/workflows 폴더 아래 workflow 파일을 yaml로 작성한다.
- GitHub Actions가 정의된 조건(on)에 맞춰 workflow를 트리거한다.

## Workflow 작성 코드

공식문서 : [https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#onworkflow_runbranchesbranches-ignore](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#onworkflow_runbranchesbranches-ignore)

```jsx
name: ci-backend
// 워크플로우를 트리거할 수 있는 이벤트 정의
on:
	pull_request:
		branches: ["main", "develop"] // 특정 브랜치에 pull_request를 보냈을 때
		paths: // 특정 디렉토리가 변경되었을 때
		- "backend/**"

// 워크플로우가 트리거되면 실행할 작업 (각 job을 병렬로 실행)
jobs:
	check-backend: // job
		name: check-backend
		runs-on: ubuntu-latest // 해당 job을 실행할 러너 환경(서버 인스턴스)
		defaults: // 해당 job의 모든 steps에 적용되는 기본 설정
			run:
				working-directory: backend // 작업 디렉토리 설정

		steps: // 해당 job에서 실행되는 일련의 태스크
			- name: checkout
				uses: actions/checkout@v3 // 재사용 가능한 외부 액션을 가져와 실행한다.

		  - name: install dependencies
		    run: npm ci // 러너 쉘로 명령 실행
		
		  - name: lint test
		    run: npm run lint
		
		  - name: unit test
		    run: npm run test
		
		  - name: build
		    run: npm run build
```

- backend 폴더에 변화가 있을 때 트리거되는 workflow (GitHub Actions에서 확인 가능)
    
![cd2](https://user-images.githubusercontent.com/109154976/205949311-d5d50c44-dd26-4962-9cb5-4492ba5f2487.jpg)
    
- `on` 언제?
    - `pull_request`
        - `branches` main/develop 브랜치에 PR을 보냈을 때 &&
        - `paths` [frontend/backend] 폴더에 변화가 있을 때
- `jobs` 무엇을?
    - `checkout` 코드(레포) 내려받기
        - `uses`: actions/checkout@v3 (public action - {owner}/{repo}@{ref})
    - `install dependencies` 패키지 설치
        - npm i
    - `lint test` 린트 테스트 (eslint)
        - npm run lint
        - errors 존재 → check fail & 이후 steps 스킵
    - `unit test` 유닛 테스트 (jest)
        - npm run test
        - failed 존재 → check fail & 이후 steps 스킵
    - `build` 빌드 (컴파일 에러 - typescript 등)
        - npm run build
        - errors 존재 → check fail & 이후 steps 스킵

# CD(Continuous Deployment) 구축

- CD(Continuous Deployment)란?
    - 지속적 배포
    - CI를 거쳐 성공적으로 병합된 내용을 사용자가 사용할 수 있는 배포 환경까지 릴리즈하는 것
    - production 레벨까지 자동으로 배포하는 것

## 목표

- main 브랜치에 push(merge) 됐을 때 자동으로 빌드 결과를 운영 서버에 배포한다.
- frontend와 backend 서버와 CD를 별도로 구축한다.

## Workflow 작성 코드 (frontend)

```jsx
name: cd-frontend

on:
  push:
    branches: ["main"] // main 브랜치에 push(merge) 됐을 때
    paths:
      - "frontend/**" // frontend 디렉토리가 변경되었을 때

jobs:
  deploy-frontend:
    name: deploy-frontend
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - name: checkout
        uses: actions/checkout@v3 // 코드(github repository) 내려받기

      - name: install dependencies
        run: npm ci // 패키지 다운로드

      - name: build
        run: npm run build // 빌드

      - name: deploy build outputs
        uses: appleboy/scp-action@master // ssh를 통한 서버 간 파일 복사 액션
        with:
          host: ${{ secrets.FE_HOST }} // 배포 서버에 대한 정보(actions secrets로 암호화)
          username: ${{ secrets.FE_USERNAME }}
          password: ${{ secrets.FE_PASSWORD }}
          port: ${{ secrets.FE_PORT }}
          source: "frontend/build/*" // 배포 서버에 복사할 빌드 폴더 및 파일
          target: "/tody" // 복사한 파일을 저장할 배포 서버 상의 경로
```

- appleboy/scp-action@master
    - 공식 문서 : https://github.com/appleboy/scp-action
    - ssh를 통한 서버 간 파일 복사를 가능하게 해주는 public 액션
    - 빌드 폴더를 통째로 배포 서버에 복사하기 위해 사용했다.
        - `source` 복사 대상 : 깃헙 액션 러너 환경에서 빌드 완료한 폴더
        - `target` 붙여넣을 경로 : 빌드 결과물을 저장할 배포 서버 상 경로
- actions secrets
    
![cd3](https://user-images.githubusercontent.com/109154976/205949397-5d2f8918-2b2f-435c-8216-c5bf86bdef40.jpg)
    
    - 깃헙 액션에서 접근할 수 있는 **암호화된 환경변수**
    - workflow yml파일에서 **${{ secrets.XXXX }}**로 접근 가능
    - .env 파일을 생성하기 위해서도 사용

## Workflow 작성 코드 (backend)

```jsx
name: cd-backend

on:
  push:
    branches: ["main"]
    paths:
      - "backend/**"

jobs:
  deploy-backend:
    name: deploy-backend
    runs-on: ubuntu-latest
    steps:
      - name: deploy to prod
        uses: appleboy/ssh-action@master
        with:
          host: ${{secrets.BE_HOST}}
          username: ${{secrets.BE_USERNAME}}
          password: ${{secrets.BE_PASSWORD}}
          port: ${{secrets.BE_PORT}}
          script: |
            cd tody
            git pull origin main
            cd backend
            npm i
            npm run build
            pm2 reload main
```

- appleboy/ssh-action@master
    - 공식 문서 : [[ssh-action](https://github.com/appleboy/ssh-action)](https://github.com/appleboy/ssh-action)
    - ssh를 통해 서버에 접속하기 위한 github action
    - 배포 서버에 들어가 명령어를 실행시키기 위해 사용했다.
        - 미리 스크립트 파일을 준비해두고 스크립트 파일을 실행시킬 수도 있다.
        - 여담이지만 배포 서버에서 git을 통해 ssh로 private한 저장소에 접근할 경우에는 배포 서버에 ssh를 만들고 해당 ssh를 해당 저장소의 권한을 가진 github id setting에 넣어줄 필요가 있다.
        
        또는 배포 서버 git client에 로그인을 하여 권한을 부여할 필요가 있을 것 같다. 이번에는 public 저장소라서 해당 작업 없이도 정상적으로 가져올 수 있는 듯 하다. 
        
        이 문제에 관해서는 제대로 알지 못하여 이런 문제가 있을 수도 있다는 것만 확실하게 적어둔다…
        

## 프론트엔드 빌드 및 배포

### 빌드

- create-react-app으로 생성한 리액트 프로젝트는 번들링을 위해 webpack을 내부적으로 사용하는 react-scripts 모듈을 제공한다. npm run build를 실행하면 build 폴더에 빌드된 결과물이 저장된다. 웹 서버를 통해 이 빌드된 결과물(정적 파일)을 클라이언트에 제공한다.

### 배포

- 사용한 웹 서버 프로그램 : `NginX`
    - 웹 서버 : 클라이언트가 요청한 HTML, CSS, JS와 같은 정적 데이터를 제공한다.
    - NginX의 장점
        
![cd4](https://user-images.githubusercontent.com/109154976/205949460-a2bc30bf-3fe6-4d7f-ac19-f141ae39176f.jpg)

        - 가볍고 빠른 성능을 추구한다.
        - **동시접속 처리에 특화**되어 있다.
            - **비동기 처리 방식**(event-driven)으로 동작하며, 고정된 프로세스만 생성하여 사용한다. 요청마다 새로운 프로세스와 스레드를 생성하지 않아 **적은 자원**으로 효율적인 운용이 가능하다.
            - Apache와의 비교
                - Apache도 웹 서버 프로그램 중 하나이다.
                - 클라이언트의 요청을 처리하는 동작 방식이 NginX와 다르다.
                - **스레드/프로세스 기반**으로 동작하며, 요청마다 새로운 프로세스나 스레드가 생성된다. **접속하는 사용자가 많으면** 그만큼 CPU와 메모리 **자원 소모가 커져 성능이 저하**될 수 있다.
    - configuration
        
        ```jsx
        server {
                listen 80 default_server;
                listen [::]:80 default_server;
        
                location / { // '/'가 prefix인 경로에 대한 설정
                        root /tody/frontend/build; // 서빙할 파일(index.html, .js등) 경로
                        index index.html index.htm; // 인덱스 파일 지정. 이 중 하나는 root 경로에 존재해야함
                        try_files $uri $uri/ /index.html; // 이 중에 root 경로에서 발견되는 파일을 서빙한다
                }
        }
        ```
        
    - 명령어
        - 설치 `sudo apt-get install nginx`
        - 설정(configuration)  `vi /etc/nginx/sites-available/default`
        - 상태 확인(active) `service nginx status`
        - 재시작 `sudo systemctl restart nginx`
            - configuration 변경 후 반드시 재시작 필요!!

## 백엔드 빌드 및 배포

### 빌드

- nest를 통해서 build

### 배포

- 배포 프로그램: `pm2`
    - pm2의 장점
        - 기본적으로 싱글 스레드인 nodejs 프로그램을 간단하게 클러스터 모듈을 통해 간단히 여러 개의 프로세스로 실행할 수 있다.
        
        
![cd5](https://user-images.githubusercontent.com/109154976/205949699-9dba509d-d047-4c15-b293-0bcf828bc7b7.jpg)

        
        - 무중단 배포를 간단하게 할 수 있다.
            
![cd6](https://user-images.githubusercontent.com/109154976/205949719-01ceb3e2-e291-47db-9ca8-bd2f77ce0774.jpg)
            

```jsx
//ecosystem.config.js
module.exports = {
  apps: [{
  name: 'app',
  script: './app.js',
  instances: 0,
  exec_mode: ‘cluster’,
  wait_ready: true,
  listen_timeout: 50000
  }]
}
```

```jsx
//app.js
const express = require('express')
const app = express()
const port = 3000
app.get('/', function (req, res) { 
  res.send('Hello World!')
})
app.listen(port, function () {
  process.send(‘ready’)
  console.log(`application is listening on port ${port}...`)
})
```

위의 ecosystem.config.js와 app.js는 express + pm2 의 예제인데 우리는 백엔드로 nest를 사용하므로 다르게 적용할 필요가 있는데 더 알아봐야한다…

- 명령어
    - 프로세스 시작 : `pm2 start <파일 위치>`
    - 프로세스 재시작 : `pm2 reload <프로세스 이름 or pid>`
    - 프로세스 목록 확인 : `pm2 list`
    - pm2 로그 확인 : `pm2 log`