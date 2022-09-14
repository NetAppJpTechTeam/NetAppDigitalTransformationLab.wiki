ANF(Azure NetApp Files)が愛用されている理由の一つはNFS、SMB、またはデュアルプロトコルが使用可能なボリュームをサポートしてます。
本章はNFSボリュームの作成についてのご案内となります。

ボリューム作成にあたって、利用しようとする関連情報が作成時に押さえていくと便利です。
![image](https://user-images.githubusercontent.com/112911595/190039709-f04035ee-c231-42fa-b6df-0ac61a68375d.png)


イメージ図のように③のところに幾つか必要項目の指定が必要になります：\
◆「Basics」\
-Quota:\
-Virtual network:Azure上使ってるリソースのV-netになりますので、もし複数のリソースを持つ場合、該当リソースのV-netを選択する \
-Delegated subnet:指定されたリソースのSubnetになりますが、もし管理上の都合によりDefault以外のSubnetを利用する場合、新規のSubnet作成も可能です。\

◆「Protocol」\
-Protocol type: \
-Configuration:\
*File Path: \
*Versions: \
*LDAP: \
*Unix Permissions: \


![image](https://user-images.githubusercontent.com/112911595/190041160-1bf77662-4683-4894-a28d-2ac29572680e.png)



◆「Tags」\
◆「Review+create」