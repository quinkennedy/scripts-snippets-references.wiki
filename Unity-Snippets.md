```
private string GetReadOnlyDirectory()
{
    string subdir = "Data";
    string fullDir = Path.Combine(Application.streamingAssetsPath, subdir);
    return fullDir;
}
```

The StreamingAssets directory in the Unity Project is a great place for json config files. Apparently you can also update these files post-build through some Unity Cloud integration thing...

For accessing user-editable files (or saving and loading configs at runtime) I have used two options. for Windows Store apps the localFolder:

```
private string GetUserAccessibleDirectory()
{
    return UnityEngine.Windows.Directory.localFolder;
}
```

and for native apps, the folder containing the application:

```
public static string GetUserAccessibleDirectory()
{
    return Directory.GetParent(Application.dataPath).FullName;
}
```