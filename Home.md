Welcome to the work wiki!

# OpenLDAP基礎

<pre>
ldapaddコマンドのオプションの意味は下表の通りです。
オプション | 意味
-- | --
-x | 簡易認証を使用する
-D | ディレクトリサーバーにバインドするDNを指定する
-W | 簡易認証のパスワードをコマンドラインではなくプロンプトで入力する
-f | エントリ情報の書かれているファイルを指定する
</pre>



# OpenLDAPのインストール

<pre>
apt install slapd ldap-utils
</pre>

## インストール終了後に sudo slapcat とコマンドを実行すると、次のような感じで自動設定されたベースDN等が確認できます。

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
</pre>


## LDIFファイル登録
<pre>
ldapadd -x -D dc=ddbj,dc=nig,dc=ac,dc=jp -W -f add_ou.ldif
</pre>

## LDIFファイル登録(ユーザ)
<pre>
add_ou.ldif  add_u11000.ldif  snap
root@ubuntu02:~# cat add_u11000.ldif
dn: cn=u11000,ou=accounts,dc=ddbj,dc=nig,dc=ac,dc=jp
objectClass: posixGroup
cn: u11000
gidNumber: 11000

dn: cn=u11000,ou=general_analysis,dc=ddbj,dc=nig,dc=ac,dc=jp
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
cn: Uchida Ryo
sn: Uchida
displayName: Uchida Ryo
givenName: Ryo
title: staff
uid: u11000
userPassword: {SSHA}8TAg5qKwfR9ufcuIvC6XTN+p2OyfF3Y2
gidNumber: 11000
homeDirectory: /home/u11000
uidNumber: 11000
gecos: Uchida Ryo
loginShell: /bin/bash
shadowExpire: -1
shadowInactive: 99999
shadowMax: 99999
shadowMin: 0
shadowWarning: 14
</pre>


<pre>
ldapadd -x -D cn=admin,dc=ddbj,dc=nig,dc=ac,dc=jp -W -f add_u11000.ldif
</pre>


