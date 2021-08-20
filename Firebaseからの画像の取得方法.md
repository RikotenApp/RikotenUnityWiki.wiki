# Firebaseからの画像の取得方法
## 環境を確認する
* UnityにFirebaseStorage.unitypackageのパッケージがインポートしてあるか確認する(RikotenUnityではすでにインポート済)。
* FirebaseにアクセスしてStorage内の階層構造を把握しつつ適切なフォルダを作成し、取得したい画像をアップロードしておく。
* Unity内で取得した画像を表示させたい位置にgameObject(主にplaneもしくはcube。ここではTestPlaneと呼ぶ)を配置しておく。
* AssetsのMaterialフォルダに適当なMaterial(ここではTestMaterialと呼ぶ)を作成しておく。
* Unity内でFirebaseからの取得をつかさどる空のgameObjectを作成し、適当なスクリプトを作成して貼り付けておく。なお空のgameObjectを作らず別のスクリプト内に併せて記述することもできるが、画像を表示させるgameObject(TestPlane)に直接スクリプトを貼り付けるのは推奨しない。

## スクリプトに記述する
ここではFirebaseStorageのimages/classroomPicture/こさっくの焼きおにぎり/image0.jpgの取得の例を挙げる。

実行する前にtestPlaneとtestMaterialにオブジェクトを代入するのを忘れないこと。


`

    public GameObject testPlane0;
    public Material testMaterial0;

    private void Start()
    {
        //以下の2文でstorageのインスタンスを生成し、FirebaseStorageのURLを紐づけている。
        Firebase.Storage.FirebaseStorage storage = Firebase.Storage.FirebaseStorage.DefaultInstance;
        Firebase.Storage.StorageReference storage_ref = 
                       storage.GetReferenceFromUrl("gs://rikotenunity.appspot.com/images/classroomPicture/こさっくの焼きおにぎり");

        //取得する画像が一枚ならtry内で宣言してもよいが複数の場合メモリの無駄が生じるためここで宣言。
        Texture2D texture = new Texture2D(1024, 1024);

        storage_ref.Child("image0.jpg").GetBytesAsync(1024 * 1024)
             .ContinueWithOnMainThread((Task<byte[]> task) =>
             {
                 if (task.IsFaulted || task.IsCanceled)
                 {
                     Debug.Log(task.Exception.ToString());
                 }
                 else
                 {
                     try
                     {
                         byte[] fileContents = task.Result;
                         texture.LoadImage(fileContents);
                         testMaterial0.SetTexture("_MainTex", texture);
                         testPlane0.GetComponent<MeshRenderer>().sharedMaterial = testMaterial0;
                         texture = new Texture2D(1024, 1024);
                     }
                     catch (Exception e)
                     {
                         Debug.Log(e);
                     }
                     Debug.Log("finished");
                 }
             });
    }
`


画像が複数の場合
`

    public GameObject testPlane0;
    public GameObject testPlane1;

    public Material testMateria0;
    public Material testMaterial;

    private void Start()
    {
        //以下の2文でstorageのインスタンスを生成し、FirebaseStorageのURLを紐づけている。
        Firebase.Storage.FirebaseStorage storage = Firebase.Storage.FirebaseStorage.DefaultInstance;
        Firebase.Storage.StorageReference storage_ref = 
                       storage.GetReferenceFromUrl("gs://rikotenunity.appspot.com/images/classroomPicture/こさっくの焼きおにぎり");

        //取得する画像が一枚ならtry内で宣言してもよいが複数の場合メモリの無駄が生じるためここで宣言。
        Texture2D texture = new Texture2D(1024, 1024);

        storage_ref.Child("image0.jpg").GetBytesAsync(1024 * 1024)
             .ContinueWithOnMainThread((Task<byte[]> task) =>
             {
                 if (task.IsFaulted || task.IsCanceled)
                 {
                     Debug.Log(task.Exception.ToString());
                 }
                 else
                 {
                     try
                     {
                         byte[] fileContents = task.Result;
                         texture.LoadImage(fileContents);
                         testMaterial0.SetTexture("_MainTex", texture);
                         testPlane0.GetComponent<MeshRenderer>().sharedMaterial = testMaterial0;
                         texture = new Texture2D(1024, 1024);
                     }
                     catch (Exception e)
                     {
                         Debug.Log(e);
                     }
                     Debug.Log("finished");
                 }
             });


        storage_ref.Child("image1.jpg").GetBytesAsync(1024 * 1024)
             .ContinueWithOnMainThread((Task<byte[]> task) =>
             {
                 if (task.IsFaulted || task.IsCanceled)
                 {
                     Debug.Log(task.Exception.ToString());
                 }
                 else
                 {
                     try
                     {
                         byte[] fileContents = task.Result;
                         texture.LoadImage(fileContents);
                         testMaterial1.SetTexture("_MainTex", texture);
                         testPlane1.GetComponent<MeshRenderer>().sharedMaterial = testMaterial1;
                         texture = new Texture2D(1024, 1024);
                     }
                     catch (Exception e)
                     {
                         Debug.Log(e);
                     }
                     Debug.Log("finished");
                 }
             });
    }
`