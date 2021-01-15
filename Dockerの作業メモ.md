```
docker build -t hidekuno/cidr-lite --file=Dockerfile --build-arg token=XXXXXXXX .
docker run -it --name cidr-lite hidekuno/cidr-lite python3 /root/cidr_search.py
docker login
docker push hidekuno/cidr-lite
docker logout
```