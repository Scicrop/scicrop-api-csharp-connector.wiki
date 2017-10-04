The application has two configuration files, described bellow. In order to edit these files, we recommend the use of good file editors, such as Atom, Brackets, Sublime Text or Notepad++. We do not recommend Windows Notepad.

Both files are located at: **<DRIVE LETTER>:\Program Files (x86)\SciCrop AgroAPI Connector\**

## agroapi.io.json ##
Configuration for connection with AgroAPI services.

```json
      "email":  " ",
      "api_id": " ",
      "hash":   " "
```

## agroapi-csharp-connector.exe.config ##
Configuration for MS-SQLServer connection.

```xml
      connectionString="Data Source=localhost;Initial Catalog=agroapi_example_db;Integrated Security=True"
```