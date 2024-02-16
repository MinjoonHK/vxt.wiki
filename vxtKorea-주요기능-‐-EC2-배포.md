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
ssh -i <key.pem> ec2-user@<ip-address> -v

```