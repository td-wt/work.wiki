Welcome to the work wiki!

# OpenLDAP基礎

<pre>
<html>
<body>
<!--StartFragment--><p style="box-sizing: inherit; margin: 0px; color: rgba(0, 0, 0, 0.82); font-family: -apple-system, BlinkMacSystemFont, &quot;Hiragino Kaku Gothic ProN&quot;, &quot;Hiragino Sans&quot;, Meiryo, sans-serif, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="box-sizing: inherit; padding: 0.2em 0.4em; background: rgba(33, 90, 160, 0.07); font-size: 0.85em; border-radius: 4px; vertical-align: 0.08em; font-family: SFMono-Regular, Consolas, &quot;Liberation Mono&quot;, Menlo, monospace, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; -webkit-font-smoothing: antialiased;">ldapadd</code><span> </span>コマンドのオプションの意味は下表の通りです。</p>
オプション | 意味
-- | --
-x | 簡易認証を使用する
-D | ディレクトリサーバーにバインドするDNを指定する
-W | 簡易認証のパスワードをコマンドラインではなくプロンプトで入力する
-f | エントリ情報の書かれているファイルを指定する

<!--EndFragment-->
</body>
</html>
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


