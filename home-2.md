# Hello

* Привет 1
* Привет 2
* Привет 3

```mermaid
flowchart TB

LargeCloud(["Пространство Облака"])

subgraph LocalCloud3["Личное облако 3"]
    cloudId3["cloud_id 3"]
end

subgraph LocalCloud2["Личное облако 2"]
    cloudId2["cloud_id 2"]
end

subgraph LocalCloud1["Личное облако 1"]
    cloudId1["cloud_id 1"]
end

subgraph Folder2["Folder 2"]
    folderId2["folder_id 2"]
end

subgraph Folder1["Folder 1"]
    folderId1["folder_id 1"]
end

subgraph Res1["Ресурс 1"]
    resId1["resourse_id 1"]
end

subgraph Res2["Ресурс 2"]
    resId2["resourse_id 2"]
end

LargeCloud --> LocalCloud1
LargeCloud --> LocalCloud2
LargeCloud --> LocalCloud3

LocalCloud1 --> Folder1
LocalCloud1 --> Folder2

Folder1 --> Res1
Folder1 --> Res2
```
