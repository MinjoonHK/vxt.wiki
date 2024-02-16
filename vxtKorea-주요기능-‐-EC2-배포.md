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

#### 4. 리눅스 머신 Update & Upgrade 와 node,nvm,pm2 설치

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