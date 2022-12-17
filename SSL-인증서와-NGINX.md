💡 사설 SSL 인증서 사용으로 발생한 오류를 해결하기 위해 **공인 SSL 인증서를 발급**해 적용했습니다. 동시에 HTTPS 적용에 관한 로직은 **NGINX가 모두 위임**하도록 개선했습니다.

# SSL 트러블슈팅

## 1. https → ws로의 요청 블락

- 에러
    
    ![image](https://user-images.githubusercontent.com/109154976/205951277-91beea5d-ed7c-4317-8708-58cd24dfe752.png)
    
    - 프론트엔드 배포 페이지 [https://j221.tk/](https://j221.tk)에서 ws://[백엔드배포ip:소켓모듈포트]로 소켓 연결 요청 시 발생
- 원인 : https → http(ws)로의 요청
- 해결 : 소켓 서버에 https(wss) 적용
    - 전 : nest websocketgateway(http:8000) → socket module → app module(https:5001)
    - 후 : multi https servers(nest application 2개 create) → socket module(https:8000) + app module(https:5001)

## 2. wss 요청 시 SSL 인증서 오류 발생

- 에러
    - wss://[백엔드배포ip:소켓서버포트] 요청 시 `NET::ERR_CERT_AUTHORITY_INVALID`
    - https://[백엔드배포ip:api서버포트] 요청 시 ssl 인증서 verification fail
    
    ![image](https://user-images.githubusercontent.com/109154976/205952260-3ea760f0-bc44-4ae3-84a4-1553a8589052.png)
    
- 원인 : self-signed 인증서 사용 (OpenSSL 소프트웨어)
    
    > If the certificate you are using is self-signed, browsers will not be able to check its validity. This means that they will treat it as **[[non valid SSL certificate](https://supporthost.com/invalid-ssl-certificate/)](https://supporthost.com/invalid-ssl-certificate/)** and will display an ERR_CERT_AUTHORITY_INVALID error warning the users trying to access your site.
    > 
    
    > **You’re using a self-signed SSL certificate.** Using a self-signed certificate can save you money, but since browsers can’t verify its validity, your visitors may run into the error in question. Browser warnings can scare a lot of users away, so we recommend against this approach.
    > 
    - 참고
        - [https://kinsta.com/knowledgebase/neterr-cert-authority-invalid/#what-the-neterr_cert_authority_invalid-error-is](https://kinsta.com/knowledgebase/neterr-cert-authority-invalid/#what-the-neterr_cert_authority_invalid-error-is)
        - [https://supporthost.com/err-cert-authority-invalid/](https://supporthost.com/err-cert-authority-invalid/)
- 해결
    - 백엔드 도메인 발급 및 적용
    - **공인 CA(인증서 발급 기관 ex.Let’s Encrypt)를 통해 백엔드 도메인에 대한 ssl 인증서 발급**
        
        > **SSL 인증서는 특정 소유자에게 권한이 있는 정식으로 등록된 정규 도메인을 대상으로만 발급이 가능**하며, 전세계 공용 자산인 IP 주소는 특정인에게 소유권이 할당되지 않았으므로 SSL 인증서 발급은 가능하지 않습니다.
        > 
        - 출처
            - [https://www.nanumtip.com/qa/224728/](https://www.nanumtip.com/qa/224728/)
    - **nginx를 통한 ssl 설정 :**
        - 백엔드 코드(nest)에서 ssl 인증, https에 관한 로직을 빼고, 해당 로직은 nginx에 모두 위임하자
        - nginx의 역할
            - redirection(80→443)
            - 포트포워딩(443→5000,8000)
            - ssl 인증서 적용

## 3. SSL 프로토콜 에러

- 에러 : https://[백엔드도메인:api서버포트], wss://[백엔드도메인:소켓서버포트] 요청 시 `ERR_SSL_PROTOCOL_ERROR`
  (`SSL routines:OPENSSL_internal:WRONG_VERSION_NUMBER`)
- 원인 : 백엔드 서버 포트 443 설정 부재
- 해결 : 백엔드 서버 포트 443으로의 접근 허용

# SSL 인증서 발급 및 HTTPS 적용

## 도메인 발급 및 DNS 설정

- freenom 발급 + dns 설정(ncp 네임 서버)

![image](https://user-images.githubusercontent.com/109154976/205952440-863e3d11-323b-4415-af3c-7e284504bd1d.png)

![image](https://user-images.githubusercontent.com/109154976/205952463-3f2f7df9-805d-454b-8c3b-aa3373c24661.png)

## Nginx configuration (backend)

[Behind a reverse proxy | Socket.IO](https://socket.io/docs/v4/reverse-proxy/)

### Backend default.conf

```jsx
server {
    server_name  [j148.tk](http://j148.tk/) www.j148.tk;

    location /api/ {
        proxy_pass http://localhost:5001/;
    }

    location /socket.io {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $host;

        proxy_pass http://localhost:8000;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/j148.tk/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/j148.tk/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = www.j148.tk) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    if ($host = j148.tk) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen       80;
    server_name  j148.tk www.j148.tk;
    return 404; # managed by Certbot

}
```

- [j148.tk](http://j148.tk) ⇒ 118.67.133.220
- 118.67.133.220 여기 물리적 서버에서 nginx랑 nest 어플리케이션이 동시에 돌아가고 있음.
- nginx port 80은 http ⇒ https port 443 (acg 설정에서 443포트를 열어야하는 이유)
- https port 443 → location /api nest http 5001 ,  location /socket.io ⇒ nest http 8000

https://[[j148.tk](http://j148.tk/)](http://j148.tk)/api → location /api 5001

wss://[[j148.tk](http://j148.tk/)](http://j148.tk) → location /socket.io 8000

## Let’s Encrypt 클라이언트를 통한 Nginx SSL 적용

- nginx를 프록시 서버로 두고 ssl 인증 관련 작업을 위임하기로 하였다.
- 공인 CA인 Let’s Encrypt에서는 무료로 SSL 인증서를 발급해줄 뿐만 아니라, Nginx 자동 설정 기능이 있는 클라이언트를 제공한다.
- ubuntu-16.06-64 기준

### Let’s Encrypt 클라이언트 다운로드

- certbot 관련 업데이트(업그레이드?)
    
    ```bash
    $ sudo apt-get update
    $ sudo apt-get install software-properties-common
    $ sudo add-apt-repository universe
    $ sudo add-apt-repository ppa:certbot/certbot
    $ sudo apt-get update
    ```
    
    - 참고
        - [[https://ruungji.tistory.com/entry/Linux-Lets-encrypt로-HTTPS-구성하기](https://ruungji.tistory.com/entry/Linux-Lets-encrypt%EB%A1%9C-HTTPS-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0)](https://ruungji.tistory.com/entry/Linux-Lets-encrypt%EB%A1%9C-HTTPS-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0)
        - [https://twpower.github.io/44-set-free-https-by-using-letsencrypt](https://twpower.github.io/44-set-free-https-by-using-letsencrypt)
- let’s encrypt 클라이언트 (certbot, nginx 플러그인) 설치
    
    ```bash
    $ sudo apt-get install certbot
    $ apt-get install python-certbot-nginx
    ```
    

### nginx configuration

- 원하는 configuration 파일에서 server_name으로 도메인 이름을 지정해놔야 한다.
    - 다음 step에서 certbot nginx 플러그인을 통해 ssl 인증서 생성과 동시에 ssl/tls용 nginx server를 자동으로 configure할 수 있다. nginx  server configuration 블록들의 server_name을 확인하여 도메인 이름과 일치할 경우 configuration을 수정해준다.
- /etc/nginx/conf.d/example.com.conf
    
    ```bash
    server {
        listen 80 default_server;
        listen [::]:80 default_server;
        #root /var/www/html;
        server_name example.com www.example.com;
    
    		#원하는 configuration
    }
    ```
    

### SSL 인증서 발급

- certbot + nginx 플러그인으로 인증서 생성
    
    ```bash
    $ sudo certbot --nginx -d example.com -d www.example.com
    ```
    
    - /etc/letsencrypt/live/[도메인 이름]에 pem 파일들(인증서)이 생성된다.
    - 동시에 server_name이 도메인 이름과 일치하는 configuration 파일을 수정해준다. (443포트 ssl/tls 설정 + redirection 설정)

### 인증서 자동 갱신 설정

- let’s encrypt 인증서는 만료기간이 90일이므로 자동 갱신을 등록하는 것이 좋다.
- crontab 작업 추가
    
    ```bash
    crontab -e
    
    # 추가
    0 12 * * * /usr/bin/certbot renew --quiet
    ```
    
- 매일 정오에 명령 실행 (30일 이내에 서버의 인증서가 만료되는지 확인하고, 만료될 경우 갱신함)