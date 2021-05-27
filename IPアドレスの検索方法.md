### 検索処理ロジック ### 
- 全レコードの内、8bit分の前方一致を行う
```
sqlite> select min(subnetmask) from ipaddr_v4;
8
sqlite> 
```
- 上記で絞ったレコードに対して、networkアドレス分の一致を行う
- IPアドレス データ表

| Class   | high-order bit | network address |global|global|
|--------|--------|--------|--------|--------|
| A | 0 |0～127|1.0.0.0 ～ 9.255.255.255|11.0.0.0 ～ 126.255.255.255|
| B | 10 |128.0～191.255|128.0.0.0 ～ 172.15.255.255|172.32.0.0 ～ 191.255.255.255|
| C | 110|192.0.0～223.255.255|192.0.0.0 ～ 192.167.255.255|192.169.0.0 ～ 223.255.255.255|
| D | 1110 | 224.0.0.0 ～ 239.255.255.255| IP multicast|RFC 1112|
| E | 1111 | 240.0.0.0 ～ 255.255.255.255|For future use, Currently not used.|RFC 6890|

| Class  | private|network|
|--------|--------|--------|
| A | 10.0.0.0 ～ 10.255.255.255|1|
| B | 172.16.0.0 ～ 172.31.255.255|16|
| C | 192.168.0.0 ～ 192.168.255.255|256|

| Class  | network|host|
|--------|--------|--------|
| A | 8| 24|
| B | 16|16|
| C | 24|8|


v0.1での結果
```
sqlite> PRAGMA case_sensitive_like=ON;
sqlite> select country, cidr from ipaddr_v4 where addr like substr('11010010111011110100111001011011',1,subnetmask) || '%';
JP|210.236.0.0/14
Run Time: real 0.069 user 0.059143 sys 0.010005
```
改良版での結果
```
sqlite> PRAGMA case_sensitive_like=ON;
sqlite> select country, cidr
   ...> from (select addr, country, cidr, subnetmask from ipaddr_v4 where addr like '11010010%') as a
   ...> where addr like substr('11010010111011110100111001011011',1,subnetmask) || '%';
JP|210.236.0.0/14
Run Time: real 0.001 user 0.001043 sys 0.000006
```