```
docker build -t hidekuno/cidr-lite --file=Dockerfile --build-arg token=XXXXXXXX .
docker login
docker push hidekuno/cidr-lite
docker logout
```