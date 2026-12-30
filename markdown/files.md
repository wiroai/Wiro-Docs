# Files

Manage folders and upload files for use with AI models.

## Overview

The Files API lets you organize and upload data that can be referenced in model runs. Common use cases include:

- **Training data**: upload datasets for fine-tuning models
- **File inputs**: provide images, audio, or documents as model inputs
- **Batch processing**: reuse uploaded files across multiple runs

## Authentication and Public File URLs

All file-management endpoints, including `FolderCreate`, `Upload`, `List`,
`Edit`, `Delete`, `CheckDisk`, and `Unzip`, require normal Wiro project or
Bearer authentication. A Run Access key can call only `Upload`, and a Read
Access key none of them (see [Key Access](/docs/projects#key-access)).

- **API Key Only projects:** send `x-api-key`.
- **Signature projects:** send `x-api-key`, `x-nonce`, and `x-signature`.
  See [Authentication](/docs/authentication) for signature generation.
- **Dashboard requests:** use the signed-in user's Bearer token.

A file's URL is public: anyone who has it can open the file, with no account and no API key. It gives no right to manage files. Use the URL as the answer gives it and don't build one yourself: it begins with `https://cdn1.wiro.ai/`, or with `https://api.wiro.ai/v1/File/` for a file stored in Istanbul (see [Where Files Are Stored](/docs/files#files-storage)).

## **POST** /File/FolderCreate

Creates a new folder to organize your uploaded files.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Folder name (letters, numbers, hyphens, underscores only) |
| `parentid` | string | No | Parent folder ID for nested structure (omit for root) |

### Response

```json
{
  "result": true,
  "errors": [],
  "list": [{
    "id": "folder-abc123",
    "name": "training-data",
    "parentid": "root-folder-id",
    "size": "0",
    "contenttype": "",
    "addedtime": "1716276543"
  }]
}
```

## **POST** /File/Upload

Uploads a file using `multipart/form-data`. You can optionally assign it to a folder.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | file | Yes | The file to upload (multipart form field) |
| `folderid` | string | No | Target folder ID (uploads to user's default folder if omitted). A Run Access key can't send it |

**File size limit:** 100 MB per file.

**Supported file types:** Images (jpg, png, gif, jpeg, webp, heic), video (mp4, webm, mov), audio (mp3, wav, m4a), documents (pdf, csv, docx, xlsx, pptx, txt, md, epub), and ZIP archives (automatically extracted).

**Run Access keys:** the file goes to your default upload folder, as when `folderid` is left out. A Run Access key can't send `folderid` or upload a ZIP archive: the call is refused with code `0` and a message that says so (see [Key Access](/docs/projects#key-access-field-limits)). To give a saved workflow a file input with a Run Access key, pass the `url` this endpoint returns.

**How long an upload is kept:** 1 month after its last use, or less when a [Data Retention](/docs/data-retention) rule covers a run that uses it (see [How Long Files Are Kept](/docs/files#files-retention)).

### Response

```json
{
  "result": true,
  "errors": [],
  "list": [{
    "id": "file-id",
    "name": "dataset.csv",
    "contenttype": "text/csv",
    "size": "1048576",
    "parentid": "folder-id",
    "url": "https://cdn1.wiro.ai/...",
    "addedtime": "1716276727",
    "accesskey": "..."
  }]
}
```

## Using Files in Runs

Once uploaded, reference a file by its URL or ID in your model run parameters. For example, an image upscaler model might accept an `inputImageUrl` parameter. Pass the URL returned from the upload response.

You don't always need to upload files first. Most models take a public URL in place of an upload, and the parameter's type decides where it goes: a `combinefileinput` takes it in the field itself (for example `inputImage` on most image models), a `fileinput` takes it in its `{id}Url` field (for example `inputImageUrl`), and a `multifileinput` takes a list in the field that puts `Url` before `Multiple` (for example `inputDocumentUrlMultiple`). See [Model Parameters](/docs/model-parameters) for each pattern.

```json
{
  "inputImageUrl": "https://cdn1.wiro.ai/...",
  "scale": 4
}
```

## Where Files Are Stored

Wiro stores the files you upload and the files your runs produce on Wiro CDN in Paris, France. With a [Data Storage](/docs/data-storage) rule they are stored in Istanbul, Türkiye instead, and a copy of them can go to a storage of your own: an S3 bucket or an SFTP server.

A program that lets only `cdn1.wiro.ai` through has to allow `api.wiro.ai` too before you save a rule for Istanbul (see [Links to Your Files](/docs/data-storage#data-storage-links)).

## How Long Files Are Kept

Wiro keeps the files you upload and the files your runs produce for 1 month. A file that nobody has used for 1 month is deleted and its URL stops working, so download the outputs you want to keep. Files that belong to something you still have are kept as long as it exists: a workflow's inputs and examples, the files of your published posts and comments, and an agent's credential files. To delete a run's files sooner, call [Task/InputOutputDelete](/docs/tasks#task-inputoutputdelete).

A [Data Retention](/docs/data-retention) rule deletes files sooner by itself. When a run's time is up, the files the run was given and the files it made are deleted, files you uploaded with `/File/Upload` included. An upload goes with the last run that used it, at the earliest 15 minutes after that run ended. An upload you never used in a run follows the 1 month above.

Files stored in Istanbul are kept for the same times. A copy in a [storage of your own](/docs/data-storage#data-storage-own) is yours: it stays there until you delete it.

## Code Examples

The examples below show **API Key Only** authentication. For a
signature-authenticated project, include the nonce and signature headers:

```bash
NONCE="$(date +%s)"
SIGNATURE="$(printf '%s' "${YOUR_API_SECRET}${NONCE}" \
  | openssl dgst -sha256 -hmac "${YOUR_API_KEY}" \
  | awk '{print $NF}')"

curl -X POST "https://api.wiro.ai/v1/File/FolderCreate" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${YOUR_API_KEY}" \
  -H "x-nonce: ${NONCE}" \
  -H "x-signature: ${SIGNATURE}" \
  -d '{"name":"training-data"}'
```

### curl (Folder)

```bash
curl -X POST "https://api.wiro.ai/v1/File/FolderCreate" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "name": "training-data"
  }'
```

### curl (Upload)

```bash
curl -X POST "https://api.wiro.ai/v1/File/Upload" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "file=@/path/to/dataset.csv" \
  -F "folderid=folder-id-here"
```

### Python

```python
import requests

headers = {
    "x-api-key": "YOUR_API_KEY",
    "Content-Type": "application/json"
}

# Create a folder
folder_resp = requests.post(
    "https://api.wiro.ai/v1/File/FolderCreate",
    headers=headers,
    json={
        "name": "training-data"
    }
)
folder_id = folder_resp.json()["list"][0]["id"]
print(f"Folder ID: {folder_id}")

# Upload a file
with open("dataset.csv", "rb") as f:
    upload_resp = requests.post(
        "https://api.wiro.ai/v1/File/Upload",
        headers={"x-api-key": "YOUR_API_KEY"},
        files={"file": f},
        data={"folderid": folder_id}
    )
file_url = upload_resp.json()["list"][0]["url"]
print(f"File URL: {file_url}")
```

### Node.js

```javascript
const axios = require('axios');
const FormData = require('form-data');
const fs = require('fs');

const headers = {
  'x-api-key': 'YOUR_API_KEY',
  'Content-Type': 'application/json'
};

// Create a folder
const folderResp = await axios.post(
  'https://api.wiro.ai/v1/File/FolderCreate',
  { name: 'training-data' },
  { headers }
);
const folderId = folderResp.data.list[0].id;
console.log('Folder ID:', folderId);

// Upload a file
const form = new FormData();
form.append('file', fs.createReadStream('dataset.csv'));
form.append('folderid', folderId);

const uploadResp = await axios.post(
  'https://api.wiro.ai/v1/File/Upload',
  form,
  { headers: { 'x-api-key': 'YOUR_API_KEY', ...form.getHeaders() } }
);
const fileUrl = uploadResp.data.list[0].url;
console.log('File URL:', fileUrl);
```

### PHP

```php
<?php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "https://api.wiro.ai/v1/File/FolderCreate");
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    "Content-Type: application/json",
    "x-api-key: YOUR_API_KEY"
]);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
    "name" => "training-data"
]));
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
curl_close($ch);
echo $response;
```

### C#

```csharp
using var client = new HttpClient();
client.DefaultRequestHeaders.Add("x-api-key", "YOUR_API_KEY");

var content = new StringContent(
    JsonSerializer.Serialize(new {
        name = "training-data"
    }),
    Encoding.UTF8, "application/json");

var response = await client.PostAsync(
    "https://api.wiro.ai/v1/File/FolderCreate", content);
var result = await response.Content.ReadAsStringAsync();
Console.WriteLine(result);
```

### Go

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "net/http"
    "io"
)

func main() {
    body, _ := json.Marshal(map[string]interface{}{
        "name": "training-data",
    })
    req, _ := http.NewRequest("POST",
        "https://api.wiro.ai/v1/File/FolderCreate",
        bytes.NewBuffer(body))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("x-api-key", "YOUR_API_KEY")

    resp, _ := http.DefaultClient.Do(req)
    defer resp.Body.Close()
    data, _ := io.ReadAll(resp.Body)
    fmt.Println(string(data))
}
```

### Swift

```swift
import Foundation

let url = URL(string: "https://api.wiro.ai/v1/File/FolderCreate")!
var request = URLRequest(url: url)
request.httpMethod = "POST"
request.setValue("application/json",
    forHTTPHeaderField: "Content-Type")
request.setValue("YOUR_API_KEY",
    forHTTPHeaderField: "x-api-key")
request.httpBody = try! JSONSerialization.data(
    withJSONObject: [
        "name": "training-data"
    ])

let (data, _) = try await URLSession.shared
    .data(for: request)
print(String(data: data, encoding: .utf8)!)
```

### Kotlin

```kotlin
import java.net.HttpURLConnection
import java.net.URL

val url = URL("https://api.wiro.ai/v1/File/FolderCreate")
val conn = url.openConnection() as HttpURLConnection
conn.requestMethod = "POST"
conn.setRequestProperty("Content-Type", "application/json")
conn.setRequestProperty("x-api-key", "YOUR_API_KEY")
conn.doOutput = true
conn.outputStream.write("""{
    "name": "training-data"
}""".toByteArray())

val response = conn.inputStream.bufferedReader().readText()
println(response)
```

### Dart

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

final response = await http.post(
  Uri.parse('https://api.wiro.ai/v1/File/FolderCreate'),
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': 'YOUR_API_KEY',
  },
  body: jsonEncode({
    'name': 'training-data',
  }),
);
print(response.body);
```
