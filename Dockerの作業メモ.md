```
docker build --target=cidr-lite -t hidekuno/cidr-lite --file=Dockerfile .
docker login
docker pull hidekuno/cidr-lite
docker logout
```