
## Server 작동법

#### naver cloud platform 접속

```shell
ssh -l root -p 9000 106.51.158
```



#### Docker build

```shell
docker build --no-cache -t [IMAGE]:[TAG] .
```



#### Docker run

```shell
docker run -d -p 5000:5000 [IMAGE]:[TAG]
```

