# 환경 구성
- (사전에 Java가 설치 되어 있어야 함)
### user/usergroup 생성 (필요 없으면 안해도 됨)
- 모든 서버에 hadoop 유저그룹과 hduser 유저 생성
```
$ sudo addgroup hadoop
$ sudo adduser --ingroup hadoop hduser
```
- sudoers file에 hduser 추가
```
$ sudo visudo
----------------------------------------------------------------------------------
hduser ALL=(ALL:ALL) ALL
```
- hduser로 로그인
```
$ su - hduser
```

### ssh 설정 (공개키 생성)
- ssh 설정 변경
```
$ sudo vi /etc/ssh/sshd_config
----------------------------------------------------------------------------------
PubkeyAuthentication yes
AuthorizedKeysFile      .ssh/authorized_keys
```

- 공개키를 생성
```
$ mkdir ~/.ssh
$ chmod 700 ~/.ssh
$ ssh-keygen -t rsa -P ""
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

- 공개키를 DataNode 각 서버에 배포 
```
$ ssh-copy-id -i ~/.ssh/id_rsa.pub 192.168.160.xx
$ ssh-copy-id -i ~/.ssh/id_rsa.pub 192.168.160.xx
$ ssh-copy-id -i ~/.ssh/id_rsa.pub 192.168.160.xx
```

- 접속 테스트
```
$ ssh 192.168.160.xx
```

### hosts 파일 수정
- hosts 파일 수정 (각 서버들의 HostName을 등록)
```
$ sudo vi /etc/hosts
----------------------------------------------------------------------------------
10.1.1.58       NameNode-01
10.1.1.59       NameNode-02
10.1.1.13       DataNode-01
10.1.1.15       DataNode-02
10.1.1.221      DataNode-03
```
- 확인
```
$ cat /etc/hosts
```


# HDFS 설치 
### data 디렉토리 생성
- 모든 서버에 data 디렉토리를 생성합니다.
```
$ sudo mkdir /data
$ sudo chown -R hduser:hadoop /data
```

- master 서버에서만 namenode 디렉토리를 생성합니다.
```
$ mkdir /data/tmp /data/namenode
```

- slave 서버들에서만 datanode와 userlogs 디렉토리를 생성합니다.
```
$ mkdir /data/tmp /data/datanode /data/userlogs
```