```
private string GetReadOnlyDirectory()
{
    string subdir = "Data";
    string fullDir = System.IO.Path.Combine(Application.streamingAssetsPath, subdir);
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

and then to parse the data:

```
public static string GetJson()
    {
        string filename = "config.json";
        string fullPath = Path.Combine(GetUserAccessibleDirectory(), filename);
        Debug.Log("[ConfigData.GetJson] looking for " + fullPath);

        if (File.Exists(fullPath))
        {
            try
            {
                return File.ReadAllText(fullPath);
            }
            catch (System.Exception e)
            {
                Debug.LogError(
                    "[ConfigData.GetJson] couldn't load data: " + e);
            }
        } else
        {
            Debug.LogWarning("[ConfigData.GetJson] didn't find config at " 
                + fullPath);
        }
        return null;
}

public static ConfigData LoadData(InjectContext ctx)
    {
        ConfigData data;
        string json = GetJson();

        if (!string.IsNullOrEmpty(json))
        {
            try
            {
                data = JsonUtility.FromJson<ConfigData>(json);
                if (data == null)
                {
                    Debug.LogWarning("[ConfigData.LoadData] " +
                        "config file was empty");
                    data = new ConfigData();
                }
            }
            catch (System.Exception e)
            {
                Debug.LogError(
                    "[ConfigData.LoadData] couldn't parse data: " + e);
                data = new ConfigData();
            }
        }
        else
        {
            data = new ConfigData();
        }

        return data;
}

public void Save()
    {
        string filename = "config_out.json";
        string fullPath = Path.Combine(GetUserAccessibleDirectory(), filename);
        Debug.Log("saving to " + fullPath);
        string json = JsonUtility.ToJson(this, true);
        try
        {
            File.WriteAllText(fullPath, json);
        } catch(System.Exception e)
        {
            Debug.LogError("[ConfigData.Save] couldn't save data: " + e);
        }
}
```