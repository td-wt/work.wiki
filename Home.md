Welcome to the work wiki!

# OpenLDAPのインストール

<pr>
apt install slapd ldap-utils
<pr>

インストール終了後に sudo slapcat とコマンドを実行すると、次のような感じで自動設定されたベースDN等が確認できます。

<pre>
root@ubuntu02:~# slapcat
dn: dc=ddbj,dc=nig,dc=ac,dc=jp
objectClass: top
objectClass: dcObject
objectClass: organization
o: accounts
dc: ddbj
structuralObjectClass: organization
entryUUID: dcdf604e-5e1f-103f-92bb-594cbd8d9d5c
creatorsName: cn=admin,dc=ddbj,dc=nig,dc=ac,dc=jp
createTimestamp: 20250103131035Z
entryCSN: 20250103131035.039478Z#000000#000#000000
modifiersName: cn=admin,dc=ddbj,dc=nig,dc=ac,dc=jp
modifyTimestamp: 20250103131035Z
<pre>