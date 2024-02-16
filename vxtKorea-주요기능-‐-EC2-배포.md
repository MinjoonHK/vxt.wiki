## 📌설명

AWS EC2 배포 및 SSL 발급 순서를 정리하였습니다.

#### 💻Steps

#### 1. Amazon EC2 Launch 하기

#### 2. windows chmod 400 설정

```
icacls.exe keyPair.pem /reset
```

```
icacls.exe keyPair.pem /grant:r "$($env.username):(r)"
```

```
icacls.exe keyPair.pem /inheritance:r
```


#### 3. amazon CLI 로 ssh 를 이용하여 연결 ip-address 는 elastic ip 사용

```
ssh -i <keyPair.pem> ec2-user@<ip-address> -v
```

#### 4. 리눅스 머신 Update & Upgrade 와 node,nvm,npm 설치

```
sudo yum update
```
```
sudo yum upgrade
```
```
sudo yum install -y git htop wget
```

##### Node 설치

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```
혹은
```
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```

##### nvm 로드하기
```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

##### nvm 버전확인
```
nvm --version
```

##### 최신버전의 node 와 npm 설치
```
nvm install --lts
```

##### node 와 npm 설치 확인
```
node --version
```
```
npm -v
```

#### 5. github 프로젝트 clone 하기
```
cd /home/ec2-user
```
```
git clone 프로젝트 주소
```

#### 6. node 실행하기
```
cd nodejs-aws-codedeploy-pipeline
```
```
npm install
```
타입스크립트를 사용하였기 때문에 build 파일의 js파일을 불러와야합니다
```
node ./build/server.js
```


#### 7. pm2 설치하기
```
npm install -g pm2
```

#### 8. pm2 실행과 저장하기
```
sudo pm2 start ./build/server.js
```
```
sudo pm2 save 
```


#### 9. SSL 발급받기 (http -> https)

##### nginx 설치하기
```
sudo apt install nginx
```
##### nginx 설정 수정하기
```
sudo nano /etc/nginx/sites-available/default
```
##### nginx 설정파일
```
location /{
proxy_pass http://<도메인 주소>;
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection 'upgrade';
proxy_set_header Host $host;
proxy_cache_bypass $http_upgrade;
}
```
##### nginx 테스트
```
sudo nginx -t
```

##### nginx 재시작
```
sudo service nginx restart
```

#### 10. 도메인 주소 구매한곳 (Route 53, Godaddy 등) 에서 레코드 추가

#### 11. Certbot 설치 및 실행
```
sudo snap install core; sudo snap refresh core
```
```
sudo apt remove certbot
```
```
sudo snap install --classic certbot
```
```
sudo ln -s /snap/bin/certbot /usr/bin/cerbot
```

##### nginx 설정 수정
```
sudo nano /etc/nginx/sites-available/default
```
```
...
server_name example.com
...
```
```
sudo nginx -t
```
```
sudo systemctl reload nginx
```
#### Certbot 으로 SSL 발급받기
```
sudo certbot --nginx -d app.example.com
```

#### 참고 자료
<a href="https://www.youtube.com/watch?v=yhiuV6cqkNs">https://www.youtube.com/watch?v=yhiuV6cqkNs</a> <br/>
<a href="https://zagg2732.tistory.com/50">https://zagg2732.tistory.com/50</a> <br/>
