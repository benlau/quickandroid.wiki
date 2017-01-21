

Obtain Context.getExternalFilesDir

`
    QAndroidJniObject activity = QAndroidJniObject::callStaticObjectMethod("org/qtproject/qt5/android/QtNative", "activity", "()Landroid/app/Activity;");
    QAndroidJniObject context = activity.callObjectMethod("getBaseContext","()Landroid/content/Context;");
    QAndroidJniObject file = context.callObjectMethod("getExternalFilesDir","(Ljava/lang/String;)Ljava/io/File;",0);
    QAndroidJniObject absolutePath = file.callObjectMethod("getAbsolutePath","()Ljava/lang/String;");
`