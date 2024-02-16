## 📌설명

AWS EC2 배포 진행 순서입니다.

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

### 5. github 프로젝트 clone 하기
```
cd /home/ec2-user
```
```
git clone 프로젝트 주소
```

### 6. node 실행하기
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


### 7. pm2 설치하기
```
npm install -g pm2
```

### 8. pm2 실행과 저장하기
```
sudo pm2 start ./build/server.js
```
```
sudo pm2 save 
```


### 9. SSL 발급받기