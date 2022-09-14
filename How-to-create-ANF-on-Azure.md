**Azure上でANFを利用する際、実行手順：**

1、NetAppアカウントが必要のため、既に持ってる方はこのステップをスキップ；まだお持ちではない方は下記の通り：

(参照公式ドキュメント: https://docs.microsoft.com/ja-jp/azure/azure-netapp-files/azure-netapp-files-quickstart-set-up-account-create-volumes?tabs=azure-portal#create-a-netapp-account)
(https://user-images.githubusercontent.com/112911595/189811208-f37daee3-ba01-4805-84e2-3a3a766b0739.png)


![image](https://user-images.githubusercontent.com/112911595/189811377-d9590b44-552e-46ea-aedf-c0eb6b378432.png)

2、容量プールの作成：
メニューバーの「ストレージ　サービス」とのカテゴリー配下の「容量プール」をクリックし、該当項目を選択し「作成」を押します。

![image](https://user-images.githubusercontent.com/112911595/189812206-bfc29a94-a03e-478d-896b-55f71c4893f5.png)

＊該当項目の詳細もし確認したい場合\
◆サービスレベル➤https://docs.microsoft.com/ja-jp/azure/azure-netapp-files/azure-netapp-files-service-levels \
◆プールサイズ➤ 容量プールの最小サイズは 4 TiB です。 容量プールのサイズは 1 TiB 単位で変更できます\
◆QoS➤[手動] と [自動] のどちらの種類の QoS を使用するかを指定します \



3、ボリュームの作成：
メニューバーの「ストレージ　サービス」とのカテゴリー配下の「ボリューム」をクリックし、NFSとSMBのどちらを選んで作成する。



**リソース削除の流れ：**　\
削除順番：まずはボリュームの削除、次は容量プール削除　\
Or \
直接的にリソースグループの削除 \
