# Data Storage

Choose where Wiro stores the files of your runs and agents, and have a copy of them sent to a storage of your own: an S3 bucket or an SFTP server.

## How Data Storage Works

A Data Storage rule covers some of your work, such as everything in your account or team, or the runs of one API key. It says two things about the files of that work:

- **Location**: where Wiro stores them. Without a rule that is Wiro CDN in Paris, France. A rule can choose Istanbul, Türkiye instead.
- **Copy**: which storage of your own gets a copy of them, if any, and whether it gets every file or only the ones your runs and agents make. You connect an S3 bucket or an SFTP server once and name it in your rules. See [Your Own Storages](#data-storage-own).

The files are the ones you give your runs and agents, the ones you upload, and the ones your runs and agents make.

Rules work the same way for a personal account's wallet and for a team's wallet. The rules of the workspace a run starts in apply: a team project's API key runs in its team, a personal project's key in your personal account, and the dashboard in the workspace you have selected.

Manage rules in the dashboard under [Controls > Data Storage](https://wiro.ai/panel/controls/data-storage), for your personal account or for the team workspace you have selected, or with the `/DataStorage` endpoints below.

<a id="data-storage-locations"></a>

### The Two Locations

| Location | In the API | What it means | File URLs begin with |
|----------|------------|---------------|----------------------|
| **Wiro CDN**: Paris, France | `paris` | What everybody has without a rule | `https://cdn1.wiro.ai/` |
| **Istanbul**: Türkiye | `istanbul` | The files are stored in Istanbul and not on Wiro CDN. Far from there they can take longer to open | `https://api.wiro.ai/v1/File/` |

A location says where Wiro stores your files. What it doesn't change:

- **Where a model runs.** See [Model Region](/docs/model-region). A model that runs at a provider gets the files it works with, and the provider keeps its own copy by its own rules (see [Model Providers](/docs/data-retention#data-retention-providers)).
- **Who can open a file.** Anyone who has a file's URL can open it, wherever they are.
- **How long a file stays.** In both locations a file that nobody has used for 1 month is deleted and its URL stops working, and a [Data Retention](/docs/data-retention) rule deletes files sooner. See [How Long Files Are Kept](/docs/files#files-retention).

<a id="data-storage-links"></a>

### Links to Your Files

Wiro gives you each file's URL in its answers, such as in the `outputs` of a run. Use it as you got it. Don't build a URL yourself and don't take one apart: the two locations write theirs in different ways, and one answer can hold both.

Before you save a rule for Istanbul, find every place where your program lets only `cdn1.wiro.ai` through, and allow `api.wiro.ai` there too: a Content Security Policy, the list of image hosts of a framework or an image proxy, a firewall, or your own check of a link.

A file's URL needs no API key and no sign-in. This is what `https://api.wiro.ai/v1/File/...` answers:

| Request | Answer |
|---------|--------|
| `GET` | The file |
| `HEAD` | The file's headers alone, such as `Content-Type` and `Content-Length` |
| `GET` with a `Range` header, such as `Range: bytes=0-1048575` | `206` and that part of the file, so that a player can start anywhere in a video and a download can go on where it stopped. One part at a time: a request for several parts gets the whole file |
| `GET` from a page on any website | The file, with `Access-Control-Allow-Origin: *`. Don't add headers such as `Authorization` or `x-api-key`: the browser would ask for permission to send them, and it isn't given |

`404` means that the file is not there any more. An SVG file is downloaded when you open its URL in a browser.

<a id="data-storage-scopes"></a>

### What a Rule Covers

Each rule covers one scope, the same scopes as [Data Retention](/docs/data-retention#data-retention-scopes). A scope and target can have one rule:

| Scope | `target` | What it covers |
|-------|----------|----------------|
| `account` | None | Every file of the account, or of the team: of every run its wallet pays for, of its agents, Studio and the Workflow Agent, and every upload |
| `member` | The member's `useruuid` from `/Team/Member/List` | One team member's files in the team (team wallets only): of the runs they start in the team workspace or with the API key of a team project they created, the files they upload there or send to an agent, and the files made by the agents they deployed |
| `project` | The project's `id` from `/Project/List` | One API key: the files of the runs made with that project's key, and the files uploaded or sent to an agent with it |
| `surface` | `web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow` | One way in, such as MCP or the LLM gateway (see [Surfaces](/docs/tasks#task-surfaces)). A file uploaded for a workflow counts on `workflow` |
| `agent` | The agent's `guid` (its `useragentguid`) | One deployed agent: the files you send it in the web chat or with the API, the files it makes, and those of the models it runs through Wiro |

A `project` rule covers everything its key starts, its saved-workflow runs included, while a `surface` rule does not follow the key: the key's saved-workflow runs count as the `workflow` surface, not the `api` surface. A file that an agent makes for a chat doesn't count for the API key the message came with. Cover it with a rule for the agent, for the `agent` surface or for the whole account.

When an API key's project or an agent moves to another workspace, its own rule is turned off, and from then on the rules of the new workspace apply. Give it a new rule there if it needs one.

<a id="data-storage-several"></a>

### When Several Rules Apply

A run can meet several rules of its wallet: the whole account's, the member's in a team, the API key's, the surface's and the agent's. Every rule that applies counts. Istanbul wins over Paris, and every storage the rules name gets its copy:

| The rules | A run with the Production key |
|-----------|-------------------------------|
| Whole account: Istanbul | Its files are stored in Istanbul |
| Whole account: Istanbul. Production key: a copy to Studio archive | Its files are stored in Istanbul, and Studio archive gets a copy |
| Whole account: a copy to Studio archive. Production key: a copy to Office server | Its files are stored on Wiro CDN, and both storages get a copy |

When two rules name the same storage, it gets one copy of each file, and every file if one of the two asks for that.

So a rule can add to what a wider rule says, but never take away from it. "Istanbul for everything, but not for this one project" is not possible: leave out the account's rule, and give a rule of its own to each API key whose files should be in Istanbul.

<a id="data-storage-changes"></a>

### When a Rule Takes Effect

A rule counts for files that are stored after you save it. Files that are already stored stay where they are, their URLs go on working, and no copy of them is sent.

- **A run** takes the rules there are when it starts. A change you make while it runs counts for the next run.
- **A file you upload** takes the rules there are when you upload it. When you use it in a run later, it stays where it is and is not copied again.
- **A workflow run** takes the rules there are when it starts, for all of its steps. When you resume a run that stopped, the steps that still run take the rules there are then.
- **When you change or remove a rule**, the copies that were already waiting are still sent.

<a id="data-storage-not-covered"></a>

### What a Rule Does Not Cover

- **Texts**: prompts, settings, answers and chats. They are not files, so a rule doesn't move them, and no storage gets a copy of them
- **What you publish**: the cover of a model, a workflow or an agent, and the sample files and posts of a model or a workflow
- **Files in the team chats and shared conversations of Wiro's own apps**
- **Files people send an agent in Telegram, Slack, Discord or another channel**: they stay with the agent. When the agent gives one to a model, a rule covers it as a file of that run
- **A phone agent's hold music**: it is stored where the rule says, but no storage of your own gets a copy

<a id="data-storage-retention"></a>

### Data Retention and Your Copies

> **The copies are yours.** Wiro never deletes them, also when Data Retention deletes the file at Wiro.

[Data Retention](/docs/data-retention) deletes files from Wiro's servers and CDN. A copy in a storage of your own stays there until you delete it. The same goes for every other way a file leaves Wiro: when nobody has used it for 1 month, when you delete it, its run or its chat, and when you delete your account. If your copies should go after some time too, delete them yourself, or let your storage do it, for example with an S3 lifecycle rule.

When a run's time is up while its files are still on their way to your storage, Data Retention waits for the copies, for an hour at most, and then deletes the run's content. A file that is deleted before its copy was made, because your storage could not be reached for longer than that, gets no copy.

<a id="data-storage-who"></a>

### Who Can Change Rules

- **Personal account**: its owner
- **Team**: a team admin or the organization owner. The person who created the team is one of its admins

The same people connect, change and disconnect the workspace's storages, on wiro.ai only.

Every team member can read the team's rules with `/DataStorage/List`. A member who is not an admin sees the name of each storage and whether it works, and can't change any rule: not their own member rule, and not the rules of the API keys they created or the agents they deployed. A deployed agent's own calls to the `/DataStorage` endpoints are refused with HTTP `403`, reads included. A Run Access key can read rules but can't change any rule, in a personal account too, and a Read Access key can't call the `/DataStorage` endpoints (see [Key Access](/docs/projects#key-access)).

<a id="data-storage-api"></a>

### Changing Rules With the API

`/DataStorage/Set` and `/DataStorage/Remove` work in the dashboard, with a signed-in user's Bearer token and with a Full Access API key:

- **With an API key**, the key's project needs Full Access (see [Key Access](/docs/projects#key-access)), and the call acts as the person who created the key's project, in that project's workspace: the creator's personal account for a personal project, the team for a team project. The key follows its creator's current role: while the creator is a team member who is not an admin, the key can read rules but not change them. A Run Access or Read Access key gets HTTP `403` from these two endpoints, in a personal account too; a Run Access key can still read rules with `/DataStorage/List`.
- **With a Bearer token**, the call acts as you, in your personal account. To work in a team, send the team's guid in the `x-team-guid` header. A call whose `x-team-guid` names a team you are not a member of, and whose organization you don't own, is refused with `You are not a member of this team.` Calls with an API key ignore this header.

`/DataStorage/List` returns the `workspace` it works in, so you can check where a change lands before you make it. Changes made with API keys are limited to 60 per workspace in any hour, counting spend limits and Model Access, Data Retention, PII Protection and Data Storage rules together. Each change is recorded with who made it and how.

<a id="data-storage-mcp"></a>

### In an AI Assistant

With the [Wiro MCP server](/docs/wiro-mcp-server), `get_controls` shows your rules and your storages, and `manage_data_storage` lists, sets and removes rules. It shows a change summary first and saves the change once you confirm it. What you don't mention stays as the rule has it, while `/DataStorage/Set` writes the whole rule. An assistant can name a storage you have connected, but it can't connect one, and no tool asks for an access key, a password or a private key. Don't paste one into a chat.

<a id="data-storage-own"></a>

## Your Own Storages

A storage of your own is an S3 bucket, at Amazon or at any other service that speaks S3, or an SFTP server. Connect it once, then name it in a rule, and Wiro sends it a copy of the files the rule covers. The files are at Wiro as well, and their URLs stay the same.

Nothing waits for a copy. A run, an upload or a message is answered as always and the copy follows, so it can reach your storage a little after the run has ended.

<a id="data-storage-connect"></a>

### Connect a Storage

Open [Controls > Data Storage](https://wiro.ai/panel/controls/data-storage), go to **Your Own Storages** and choose **Connect Storage**. An account or team can have 10.

- **Who can do it**: a signed-in person who can [change the workspace's rules](#data-storage-who), after confirming that it's them. This works on wiro.ai only. An API key, an app, an agent or an AI assistant can't connect, change, test or disconnect a storage, so there is no API request for it.
- **What Wiro tries**: it writes a small file, `wiro-connection-test.txt`, into the folder you give and deletes it again. The storage is saved only when the file went through, which can take up to 30 seconds. If your key or user may not delete files, the small file stays there and the page says so.
- **Your key or password**: Wiro encrypts it and never shows it again. When you change the address or the account it was given for, you enter it anew: for S3 that is the service address or the access key ID, for SFTP the server, the port, the user name or the fingerprint.
- **Who hears of it**: everyone who can change the workspace's rules gets a mail when a storage is connected, changed or disconnected. A new name alone sends none.

The storage has to be reachable from the internet. What Wiro does there: it writes the copies into the folder you give, and makes the folders for them. It deletes only its own small test file and what is left of a copy that broke off on its way. It doesn't list or read your files.

<a id="data-storage-s3"></a>

### An S3 Bucket

| Field | What to enter |
|-------|---------------|
| Name | What you want to call the storage, up to 60 characters. The rules and the mails name it by this |
| Bucket | The bucket's name alone, without `s3://` or a path |
| Region | The bucket's own region, such as `eu-central-1`. Left empty, Wiro finds it at Amazon and uses `auto` at another service |
| Service Address | For Amazon S3, leave it empty. For another service, its S3 address, such as `https://s3.example.com`, without the bucket or a path |
| Folder | Where in the bucket the files go, such as `wiro`. Left empty, they go directly into the bucket |
| Access Key ID and Secret Access Key | An access key that may write into the folder. At Amazon, the key of an IAM user, which starts with `AKIA`: a temporary key works for a few hours only, so it is refused |

<a id="data-storage-s3-policy"></a>

### What the S3 Key Has to Be Allowed to Do

Give Wiro a key of its own that can do nothing but write into this one folder. At Amazon, that is the key of an IAM user with this policy. Put in the names of your bucket and your folder:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:AbortMultipartUpload"],
      "Resource": "arn:aws:s3:::YOUR_BUCKET/YOUR_FOLDER/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET/YOUR_FOLDER/wiro-connection-test.txt"
    }
  ]
}
```

- `s3:PutObject` is all that a copy needs. A bucket that encrypts its files with a KMS key of your own needs `kms:GenerateDataKey` and `kms:Decrypt` on that key too.
- `s3:AbortMultipartUpload` lets Wiro clear away a file that broke off on its way. Files over 8 MB are sent in parts.
- `s3:DeleteObject` is for the small test file alone. Without it everything works too, and `wiro-connection-test.txt` stays in the folder.

Without a folder, leave `YOUR_FOLDER/` out. The bucket itself can stay private: Wiro needs no public access to it.

**Unfinished uploads.** When a connection breaks off, parts of a large file can stay in the bucket. They don't show in its file list, but your provider charges for them. A lifecycle rule on the bucket removes them after a day:

```json
{
  "Rules": [
    {
      "ID": "remove-unfinished-uploads",
      "Status": "Enabled",
      "Filter": { "Prefix": "YOUR_FOLDER/" },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 1 }
    }
  ]
}
```

If the bucket has lifecycle rules already, add this one to them: saving a new lifecycle configuration replaces the old one.

<a id="data-storage-sftp"></a>

### An SFTP Server

| Field | What to enter |
|-------|---------------|
| Name | What you want to call the storage, up to 60 characters. The rules and the mails name it by this |
| Server and Port | The server's name or address alone, such as `sftp.example.com`. Left empty, the port is `22` |
| User Name | A user who may write files, make folders and rename files in the folder |
| Password or Private Key | One of the two. A private key is the whole file, from `BEGIN` to `END`, with its passphrase if it has one. From PuTTY, export it as an OpenSSH key first |
| Folder | Where the files go: `wiro` for a folder in the user's own folder, `/data/wiro` for a place of its own on the server. Left empty, they go directly into the user's own folder |
| Server Fingerprint | The fingerprint of the server's key, such as `SHA256:GncH9GFFkAuHi9H2dW9R6M/BRNVavc6BdfmxQRXdmAU`. Left empty, Wiro saves the one the server shows the first time |

**The fingerprint** tells your server apart from any other. The page shows the one that was saved. It has to be one of your server's, which this command lists:

```bash
ssh-keyscan -p 22 sftp.example.com 2>/dev/null | ssh-keygen -lf -
```

If the server later shows another fingerprint, Wiro sends it neither the password nor a file, and the page says so. When you have changed the server on purpose, clear the fingerprint, enter the password or the private key again and save.

Wiro writes each file under a name that ends in `.part` and renames it when all of it is there. A program that watches the folder can leave out names that end in `.part`. When a connection breaks off, the `.part` file stays there until the next try writes it anew.

<a id="data-storage-paths"></a>

### Where the Files Go

Under the folder you gave, every copy has a fixed place, so your programs can find it. The days are in UTC:

| Files | Path |
|-------|------|
| What a run made | `outputs/<day the run ended>/<task id>/<file>` |
| What was given to a run or an agent, and what you uploaded | `uploads/<day it came>/<8 characters>-<file name>` |
| What an agent made for a chat | `agents/<day it was made>/<8 characters>-<file name>` |

In the folder `wiro`, that is for example:

```text
wiro/outputs/2026-12-30/8874129/0.png
wiro/uploads/2026-12-30/3f9a1c20-photo.jpg
wiro/agents/2026-12-30/7be04d95-report.pdf
```

- The task id is the run's `id` in [`/Task/Detail`](/docs/tasks#task-detail), and the file has the `name` it has in the run's `outputs`. If a run made folders, they are kept: `outputs/2026-12-30/8874129/frames/0001.png`.
- In `uploads` and `agents`, the file name is the last part of the file's URL at Wiro. The 8 characters before it keep two files with the same name apart.
- A file name of more than 240 characters is cut short, because many servers take no longer one. 8 characters before its ending keep two such files apart.
- A rule that copies only what runs and agents make (`copies` is `outputs`) sends nothing to `uploads`.
- A file goes to the same place on every try, so a copy that is sent twice is there once. A file that already has that name is written over.

<a id="data-storage-failing"></a>

### When a Storage Can't Be Reached

Nothing at Wiro stops. Your runs, uploads and messages go on, and their files are at Wiro as always. Only the copies wait:

- **How long**: a file waits for up to 7 days, and Wiro keeps trying the storage, about once an hour after the first tries. When it takes files again, what waits is sent by itself.
- **How fast**: a file may take 3 minutes and a second more for every 256 KB, so a file of 100 MB has about 10 minutes. A storage that needs longer is tried again later, like one that can't be reached.
- **One file**: a storage that takes other files and refuses one, because it is too large for example, holds nothing else up. Wiro tries that file again by itself for up to 7 days.
- **What you see**: [Controls > Data Storage](https://wiro.ai/panel/controls/data-storage) shows since when the storage takes no files and why, how many files wait, how many could not be copied, and why the last one was refused. `/DataStorage/List` returns the same as `state`, `failingsince`, `lasterror`, `waiting`, `failed` and `failederror`.
- **The mail**: when the storage has taken no file for an hour, everyone who can change the workspace's rules gets one mail with the reason. Wiro sends another only if the storage worked in between.
- **Try Again**: when the cause is gone, **Try Again** on the page sends what waits at once, and what could not be copied once more. **Test** writes the small test file again and shows what is still wrong.

A file that Wiro has deleted in the meantime can't be copied any more. See [Data Retention and Your Copies](#data-storage-retention).

<a id="data-storage-disconnect"></a>

### Change or Disconnect a Storage

**Edit** changes a storage's name, address, folder, key or password, and Wiro tries it again before it saves. New copies go to the new place. The ones that were made stay where they are. An S3 bucket can't become an SFTP server: connect that as a new storage.

**Disconnect** deletes the key or password Wiro has. If rules still name the storage or files wait for it, the page tells you first. Those rules then send no copy any more, a rule that asked for nothing but that copy is removed, and the files that waited are not sent. What is in your storage stays there.

When you delete your account or a team, its rules and storages go with it, and the keys and passwords too. The copies in your storages stay.

## **POST** /DataStorage/List

Returns the Data Storage rules of the call's workspace, its connected storages, what a rule can choose, and how the call itself counts. A team project's API key reads its team, a personal project's key your personal account, and the dashboard the workspace you have selected (see [Changing Rules With the API](#data-storage-api)). Any team member can call it, and it works with a Full Access or Run Access API key. Send an empty body: `{}`.

### Response

```json
{
  "result": true,
  "errors": [],
  "workspace": {
    "type": "team",
    "teamguid": "0d9aade4-d31b-4b97-88f3-a90482f080ea",
    "canmanage": true
  },
  "caller": {
    "surface": "api",
    "projectid": "48211",
    "keyaccess": "full"
  },
  "rules": [
    {
      "guid": "5d0f7c1e-93a2-4b6c-8f15-2e7a9c4b1d30",
      "scope": "account",
      "target": "",
      "targetlabel": null,
      "location": "istanbul",
      "storageguid": null,
      "copies": "all",
      "createdat": 1798502400,
      "updatedat": 1798502400,
      "updatedby": { "useruuid": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f", "label": "the organization owner" }
    },
    {
      "guid": "b82e4f60-1c7d-4a95-a3e8-6f0d9b2c5714",
      "scope": "project",
      "target": "48211",
      "targetlabel": "Production",
      "location": "paris",
      "storageguid": "f4c81b2e-7d05-4a3f-9b6e-1c8d2a5e7f90",
      "copies": "outputs",
      "createdat": 1798506000,
      "updatedat": 1798509600,
      "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
    },
    {
      "guid": "e6a13b97-48d0-4f2e-9c71-d05b8e3f6a42",
      "scope": "agent",
      "target": "6e4bbd6f-6b73-4421-adae-e9599ba2e317",
      "targetlabel": "Support Assistant",
      "location": "paris",
      "storageguid": "a27d5c94-3e18-4f60-b1d7-85c0f9e6342b",
      "copies": "all",
      "createdat": 1798513200,
      "updatedat": 1798513200,
      "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
    }
  ],
  "storages": [
    {
      "guid": "f4c81b2e-7d05-4a3f-9b6e-1c8d2a5e7f90",
      "kind": "s3",
      "name": "Studio archive",
      "settings": {
        "bucket": "acme-files",
        "region": "eu-central-1",
        "endpoint": null,
        "accesskeyid": "AKIA…MPLE",
        "folder": "wiro"
      },
      "state": "ok",
      "failingsince": null,
      "lasterror": null,
      "lastcopyat": 1798689600,
      "copiedfiles": 1284,
      "copiedbytes": 3221225472,
      "createdat": 1798505400,
      "updatedat": 1798505400,
      "waiting": 0,
      "failed": 0,
      "failederror": null,
      "rules": 1
    },
    {
      "guid": "a27d5c94-3e18-4f60-b1d7-85c0f9e6342b",
      "kind": "sftp",
      "name": "Office server",
      "settings": {
        "host": "sftp.example.com",
        "port": 22,
        "username": "wiro",
        "hostkey": "SHA256:GncH9GFFkAuHi9H2dW9R6M/BRNVavc6BdfmxQRXdmAU",
        "folder": "/data/wiro",
        "login": "privatekey"
      },
      "state": "failing",
      "failingsince": 1798686000,
      "lasterror": "The server didn't answer in time.",
      "lastcopyat": 1798682400,
      "copiedfiles": 96,
      "copiedbytes": 48234496,
      "createdat": 1798512600,
      "updatedat": 1798512600,
      "waiting": 12,
      "failed": 0,
      "failederror": null,
      "rules": 1
    }
  ],
  "choices": {
    "locations": ["paris", "istanbul"],
    "copies": ["outputs", "all"],
    "maxstorages": 10
  },
  "canconnect": false
}
```

| Field | Description |
|-------|-------------|
| `workspace.type` | `team` or `personal` |
| `workspace.teamguid` | The team's guid, or `null` for a personal account |
| `workspace.canmanage` | Whether the caller can change rules in this workspace: `true` for a personal account's owner, a team admin and the organization owner, also with the Full Access API key of a project they created; `false` for other team members and their keys, and for a Run Access key |
| `caller.surface` | The surface this call counts on, such as `api` for a call with an API key (see [Surfaces](/docs/tasks#task-surfaces)) |
| `caller.projectid` | The project id of the API key the call used, or `null` without a key |
| `caller.keyaccess` | The [Key Access](/docs/projects#key-access) of the API key the call used: `full` or `run`; `null` for a signed-in call without a key |
| `rules[].guid` | The rule's guid, for `/DataStorage/Remove` |
| `rules[].scope` | `account`, `member`, `project`, `surface` or `agent` |
| `rules[].target` | The member's `useruuid`, the project id, the surface or the agent's guid; `""` for `account` |
| `rules[].targetlabel` | The member's name, the project's name, the agent's title or the surface's label; `null` for `account` |
| `rules[].location` | Where Wiro stores the files: `paris` or `istanbul` |
| `rules[].storageguid` | The storage of your own that gets a copy: the `guid` of a row in `storages`. `null` for no copy |
| `rules[].copies` | What is copied there: `all` is every file, the ones given and the ones made; `outputs` is only what runs and agents make |
| `rules[].createdat`, `rules[].updatedat` | When the rule was added and last changed, in Unix seconds |
| `rules[].updatedby` | Who changed the rule last: `useruuid` and `label`, the person's name, or their email when they have no name. In a team, the owner of its organization who is not a member of the team is labeled `the organization owner`, and someone who has left the team has a `null` label. A change made with an API key names the person who created the key's project |
| `storages[].guid` | The storage's guid, for `storageguid` in `/DataStorage/Set` |
| `storages[].kind` | `s3` or `sftp` |
| `storages[].name` | The name its people gave it |
| `storages[].settings` | Where it is, and never its key or password. For `s3`: `bucket`, `region`, `endpoint` (the service address, `null` for Amazon S3), `accesskeyid` (its first and last 4 characters) and `folder`. For `sftp`: `host`, `port`, `username`, `hostkey` (the server's fingerprint), `folder` and `login` (`password` or `privatekey`) |
| `storages[].state` | `ok`, or `failing` while the storage takes no files |
| `storages[].failingsince` | Since when it takes no files, in Unix seconds. `null` while it is `ok` |
| `storages[].lasterror` | Why, in one sentence. `null` while it is `ok` |
| `storages[].lastcopyat` | When it last took a file, in Unix seconds. `null` before the first one |
| `storages[].copiedfiles`, `storages[].copiedbytes` | How many files it has taken, and how many bytes that is |
| `storages[].createdat`, `storages[].updatedat` | When the storage was connected and last changed, in Unix seconds |
| `storages[].waiting` | How many files wait to be copied |
| `storages[].failed` | How many files could not be copied, counted for 35 days. **Try Again** on wiro.ai sends them once more |
| `storages[].failederror` | Why the last file that the storage refused could not be copied, in one sentence, also while Wiro still tries it. `null` when there is none |
| `storages[].rules` | How many rules name the storage |
| `choices` | What a rule can choose from: `locations`, `copies`, and `maxstorages`, how many storages a workspace can have |
| `canconnect` | Whether this caller can connect, change and disconnect storages: `true` only for a signed-in person on wiro.ai who can change the workspace's rules. Always `false` for an API key |

For a caller who can't change the rules, such as another team member or a Run Access key, a storage has only `guid`, `kind`, `name` and `state`.

<a id="data-storage-set"></a>

## **POST** /DataStorage/Set

Adds a rule to the call's workspace, or replaces the rule with the same `scope` and `target`. The call writes the whole rule: a field you leave out gets its default, not the value the old rule had. Only the people who can change rules can call it (see [Who Can Change Rules](#data-storage-who)), in the dashboard, with a Bearer token or with a Full Access API key.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `scope` | string | Yes | `"account"`, `"member"`, `"project"`, `"surface"` or `"agent"`. See [What a Rule Covers](#data-storage-scopes) |
| `target` | string | For every scope but `account` | The member's `useruuid`, the project's `id`, the surface (`web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow`) or the agent's guid. Leave it out for `account` |
| `location` | string | No | Where Wiro stores the files: `"paris"` or `"istanbul"`. Default: `"paris"` |
| `storageguid` | string | With `"paris"` | The storage of your own that gets a copy: its `guid` from `/DataStorage/List`. `null` or left out: no copy |
| `copies` | string | No | What is copied there: `"all"` for every file, or `"outputs"` for only what runs and agents make. Default: `"all"` |

### Examples

**Store the files of the whole account or team in Istanbul:**

```json
{
  "scope": "account",
  "location": "istanbul"
}
```

**Leave the files of one API key's runs on Wiro CDN, and copy what the runs make to a storage of your own:**

```json
{
  "scope": "project",
  "target": "48211",
  "storageguid": "f4c81b2e-7d05-4a3f-9b6e-1c8d2a5e7f90",
  "copies": "outputs"
}
```

**Store one agent's files in Istanbul, and copy every one of them to a storage of your own:**

```json
{
  "scope": "agent",
  "target": "6e4bbd6f-6b73-4421-adae-e9599ba2e317",
  "location": "istanbul",
  "storageguid": "a27d5c94-3e18-4f60-b1d7-85c0f9e6342b",
  "copies": "all"
}
```

### Response

`rule` is the rule as saved, shaped like a row of `/DataStorage/List`:

```json
{
  "result": true,
  "errors": [],
  "rule": {
    "guid": "b82e4f60-1c7d-4a95-a3e8-6f0d9b2c5714",
    "scope": "project",
    "target": "48211",
    "targetlabel": "Production",
    "location": "paris",
    "storageguid": "f4c81b2e-7d05-4a3f-9b6e-1c8d2a5e7f90",
    "copies": "outputs",
    "createdat": 1798506000,
    "updatedat": 1798509600,
    "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
  }
}
```

### Errors

| Error | Cause |
|-------|-------|
| `scope must be one of account, member, project, surface, agent.` | `scope` is missing or not one of the five scopes |
| `Member rules exist only in a team workspace.` | A `member` rule in a personal account |
| `target is required for this scope.` | No `target` for a `member`, `project`, `surface` or `agent` rule |
| `A surface is one of web, api, mcp, llm-gateway, extension, apps, agent, studio, workflow-agent, workflow.` | A `surface` rule with another `target` |
| `target must be a project id.` | A `project` rule whose `target` is not a project id |
| `target is too long.` | A `target` of more than 200 characters |
| `location must be paris or istanbul.` | Another `location` |
| `storageguid must be the guid of a connected storage.` | A `storageguid` that is not a guid, such as the storage's name |
| `copies must be outputs or all.` | Another `copies` |
| `Files are kept in Paris without a rule. Choose Istanbul, a storage of your own, or both.` | The rule has the location `paris`, or none, and no `storageguid`, so it would change nothing |
| `You are not a member of this team.` | With a Bearer token, `x-team-guid` names a team you are not a member of, and whose organization you don't own |
| `Only a team admin or the organization owner can change this rule.` | In a team, a signed-in caller is not a team admin or the organization owner |
| `This API key acts as the person who created it, who is a member of this team. Only a team admin or the organization owner can change this rule.` | With an API key, the person who created the key's project is a team member who is not an admin |
| `This project's API key has Run access: it can find and run models and track its tasks, but it can't call /DataStorage/Set. A signed-in owner or admin can change the project's Key Access.` | HTTP `403`. The key's project has Run Access, which reads rules but can't change them. A Read Access key gets the Read Access message (see [Key Access](/docs/projects#key-access-refusal)) |
| `That person is not an active member of this team.` | A `member` rule for someone who is not an active member of the team |
| `That API key's project is not in this workspace.` | A `project` rule for a project of another workspace |
| `That agent is not in this workspace.` | An `agent` rule for an agent of another workspace |
| `That storage is not connected to this workspace.` | A `storageguid` of another workspace, or of a storage that was disconnected |
| `Too many changes to Controls in the last hour. Try again later.` | API keys have changed this workspace's Controls 60 times in the last hour: spend limits and the rules of Model Access, Data Retention, PII Protection and Data Storage count together |
| `The rule is saved, but it could not be shown. List the rules to see it.` | The rule counts from now on. Read it with `/DataStorage/List` |

Every error comes with `result: false` and code `0`, and with HTTP `200` unless its row says otherwise. A message that ends in `Try again in a moment.`, such as `The rule could not be saved. Try again in a moment.`, means that Wiro could not do it just then and nothing changed: send the call again.

## **POST** /DataStorage/Remove

Removes a rule from the call's workspace. Files that are stored already stay where they are, and copies that were already waiting are still sent. The people who can change rules can remove one, in the dashboard, with a Bearer token or with a Full Access API key.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `guid` | string | Yes | The rule's `guid` from `/DataStorage/List` |

### Response

```json
{
  "result": true,
  "errors": []
}
```

### Errors

| Error | Cause |
|-------|-------|
| `guid is required.` | No `guid` was sent |
| `Rule not found in this workspace.` | The guid is not a rule of the call's workspace, or it was already removed |
| `You are not a member of this team.` | With a Bearer token, `x-team-guid` names a team you are not a member of, and whose organization you don't own |
| `Only a team admin or the organization owner can change this rule.` | In a team, a signed-in caller is not a team admin or the organization owner |
| `This API key acts as the person who created it, who is a member of this team. Only a team admin or the organization owner can change this rule.` | With an API key, the person who created the key's project is a team member who is not an admin |
| `This project's API key has Run access: it can find and run models and track its tasks, but it can't call /DataStorage/Remove. A signed-in owner or admin can change the project's Key Access.` | HTTP `403`. The key's project has Run Access, which reads rules but can't change them. A Read Access key gets the Read Access message (see [Key Access](/docs/projects#key-access-refusal)) |
| `Too many changes to Controls in the last hour. Try again later.` | API keys have changed this workspace's Controls 60 times in the last hour: spend limits and the rules of Model Access, Data Retention, PII Protection and Data Storage count together |

## Code Examples

Each example finds a connected storage by its name, then saves a rule that stores the files of one API key's runs in Istanbul and copies them to that storage. The last call removes the rule again.

### curl

```bash
#!/bin/bash
# Store the files of one API key's runs in Istanbul, and copy them to a storage of your own

API_KEY="YOUR_API_KEY" # its project needs Full Access
BASE_URL="https://api.wiro.ai/v1"

# 1. List the connected storages, for the guid of the one you want
curl -s -X POST "$BASE_URL/DataStorage/List" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{}'

# 2. Save the rule
curl -s -X POST "$BASE_URL/DataStorage/Set" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"scope": "project", "target": "48211", "location": "istanbul", "storageguid": "f4c81b2e-7d05-4a3f-9b6e-1c8d2a5e7f90", "copies": "all"}'

# 3. Remove the rule again, by its guid
curl -s -X POST "$BASE_URL/DataStorage/Remove" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"guid": "b82e4f60-1c7d-4a95-a3e8-6f0d9b2c5714"}'
```

### Python

```python
import requests

API_KEY = "YOUR_API_KEY"  # its project needs Full Access
BASE_URL = "https://api.wiro.ai/v1"


def call(path, body):
    response = requests.post(
        f"{BASE_URL}{path}",
        headers={"x-api-key": API_KEY, "Content-Type": "application/json"},
        json=body,
    )
    data = response.json()
    if data.get("result") is not True:
        raise RuntimeError(f"{path} was refused: {data.get('errors')}")
    return data


# 1. Find a connected storage by its name
storages = call("/DataStorage/List", {})["storages"]
storage = next(row for row in storages if row["name"] == "Studio archive")

# 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
saved = call("/DataStorage/Set", {
    "scope": "project",
    "target": "48211",
    "location": "istanbul",
    "storageguid": storage["guid"],
    "copies": "all",
})
print("Rule:", saved["rule"]["guid"])

# 3. Remove the rule again
call("/DataStorage/Remove", {"guid": saved["rule"]["guid"]})
```

### Node.js

```javascript
const axios = require('axios');

const API_KEY = 'YOUR_API_KEY'; // its project needs Full Access
const BASE_URL = 'https://api.wiro.ai/v1';

async function call(path, body) {
  const { data } = await axios.post(`${BASE_URL}${path}`, body, {
    headers: { 'x-api-key': API_KEY, 'Content-Type': 'application/json' },
    validateStatus: () => true
  });
  if (data.result !== true) {
    throw new Error(`${path} was refused: ${JSON.stringify(data.errors)}`);
  }
  return data;
}

async function main() {
  // 1. Find a connected storage by its name
  const { storages } = await call('/DataStorage/List', {});
  const storage = storages.find((row) => row.name === 'Studio archive');

  // 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
  const saved = await call('/DataStorage/Set', {
    scope: 'project',
    target: '48211',
    location: 'istanbul',
    storageguid: storage.guid,
    copies: 'all'
  });
  console.log('Rule:', saved.rule.guid);

  // 3. Remove the rule again
  await call('/DataStorage/Remove', { guid: saved.rule.guid });
}

main().catch((error) => console.error(error.message));
```

### PHP

```php
<?php
$apiKey = 'YOUR_API_KEY'; // its project needs Full Access
$baseUrl = 'https://api.wiro.ai/v1';

function call(string $url, string $apiKey, array $body): array {
    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_HTTPHEADER => [
            'Content-Type: application/json',
            'x-api-key: ' . $apiKey,
        ],
        CURLOPT_POSTFIELDS => json_encode((object) $body),
    ]);
    $data = json_decode(curl_exec($ch), true);
    curl_close($ch);

    if (($data['result'] ?? false) !== true) {
        throw new RuntimeException($url . ' was refused: ' . json_encode($data['errors'] ?? null));
    }
    return $data;
}

// 1. Find a connected storage by its name
$storages = call($baseUrl . '/DataStorage/List', $apiKey, [])['storages'];
$guids = array_column($storages, 'guid', 'name');

// 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
$saved = call($baseUrl . '/DataStorage/Set', $apiKey, [
    'scope' => 'project',
    'target' => '48211',
    'location' => 'istanbul',
    'storageguid' => $guids['Studio archive'],
    'copies' => 'all',
]);
echo "Rule: {$saved['rule']['guid']}\n";

// 3. Remove the rule again
call($baseUrl . '/DataStorage/Remove', $apiKey, ['guid' => $saved['rule']['guid']]);
```

### C#

```csharp
using System.Net.Http.Json;
using System.Text.Json;

var apiKey = "YOUR_API_KEY"; // its project needs Full Access
var baseUrl = "https://api.wiro.ai/v1";

using var http = new HttpClient();
http.DefaultRequestHeaders.Add("x-api-key", apiKey);

async Task<JsonElement> Call(string path, object body)
{
    var response = await http.PostAsJsonAsync(baseUrl + path, body);
    var data = await response.Content.ReadFromJsonAsync<JsonElement>();
    if (!data.TryGetProperty("result", out var result) || result.ValueKind != JsonValueKind.True)
        throw new Exception($"{path} was refused: {data}");
    return data;
}

// 1. Find a connected storage by its name
var list = await Call("/DataStorage/List", new { });
var storage = list.GetProperty("storages").EnumerateArray()
    .First(row => row.GetProperty("name").GetString() == "Studio archive");

// 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
var saved = await Call("/DataStorage/Set", new
{
    scope = "project",
    target = "48211",
    location = "istanbul",
    storageguid = storage.GetProperty("guid").GetString(),
    copies = "all"
});
var guid = saved.GetProperty("rule").GetProperty("guid").GetString();
Console.WriteLine($"Rule: {guid}");

// 3. Remove the rule again
await Call("/DataStorage/Remove", new { guid });
```

### Go

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
)

const (
	apiKey  = "YOUR_API_KEY" // its project needs Full Access
	baseURL = "https://api.wiro.ai/v1"
)

type rule struct {
	GUID string `json:"guid"`
}

type storage struct {
	GUID string `json:"guid"`
	Name string `json:"name"`
}

type answer struct {
	Result   bool            `json:"result"`
	Errors   json.RawMessage `json:"errors"`
	Rule     rule            `json:"rule"`
	Storages []storage       `json:"storages"`
}

func call(path string, body map[string]string) answer {
	payload, _ := json.Marshal(body)
	req, _ := http.NewRequest("POST", baseURL+path, bytes.NewBuffer(payload))
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("x-api-key", apiKey)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		log.Fatal(err)
	}
	defer resp.Body.Close()

	var data answer
	if err := json.NewDecoder(resp.Body).Decode(&data); err != nil {
		log.Fatal(err)
	}
	if !data.Result {
		log.Fatalf("%s was refused: %s", path, data.Errors)
	}
	return data
}

func main() {
	// 1. Find a connected storage by its name
	var storageGUID string
	for _, row := range call("/DataStorage/List", map[string]string{}).Storages {
		if row.Name == "Studio archive" {
			storageGUID = row.GUID
		}
	}

	// 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
	saved := call("/DataStorage/Set", map[string]string{
		"scope":       "project",
		"target":      "48211",
		"location":    "istanbul",
		"storageguid": storageGUID,
		"copies":      "all",
	})
	fmt.Println("Rule:", saved.Rule.GUID)

	// 3. Remove the rule again
	call("/DataStorage/Remove", map[string]string{"guid": saved.Rule.GUID})
}
```

### Swift

```swift
import Foundation

let apiKey = "YOUR_API_KEY" // its project needs Full Access
let baseUrl = "https://api.wiro.ai/v1"

struct Refused: Error {
    let path: String
    let errors: String
}

func call(_ path: String, _ body: [String: Any]) async throws -> [String: Any] {
    var request = URLRequest(url: URL(string: baseUrl + path)!)
    request.httpMethod = "POST"
    request.addValue("application/json", forHTTPHeaderField: "Content-Type")
    request.addValue(apiKey, forHTTPHeaderField: "x-api-key")
    request.httpBody = try JSONSerialization.data(withJSONObject: body)

    let (data, _) = try await URLSession.shared.data(for: request)
    let answer = try JSONSerialization.jsonObject(with: data) as? [String: Any] ?? [:]
    guard answer["result"] as? Bool == true else {
        throw Refused(path: path, errors: String(describing: answer["errors"] ?? ""))
    }
    return answer
}

// 1. Find a connected storage by its name
let list = try await call("/DataStorage/List", [:])
let storages = list["storages"] as? [[String: Any]] ?? []
let storage = storages.first { $0["name"] as? String == "Studio archive" }

// 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
let saved = try await call("/DataStorage/Set", [
    "scope": "project",
    "target": "48211",
    "location": "istanbul",
    "storageguid": storage?["guid"] as? String ?? "",
    "copies": "all"
])
let guid = (saved["rule"] as? [String: Any])?["guid"] as? String ?? ""
print("Rule: \(guid)")

// 3. Remove the rule again
_ = try await call("/DataStorage/Remove", ["guid": guid])
```

### Kotlin

```kotlin
import java.net.URI
import java.net.http.HttpClient
import java.net.http.HttpRequest
import java.net.http.HttpResponse
import com.google.gson.Gson
import com.google.gson.JsonObject

val apiKey = "YOUR_API_KEY" // its project needs Full Access
val baseUrl = "https://api.wiro.ai/v1"
val client: HttpClient = HttpClient.newHttpClient()
val gson = Gson()

fun call(path: String, body: Map<String, Any?>): JsonObject {
    val request = HttpRequest.newBuilder()
        .uri(URI.create(baseUrl + path))
        .header("Content-Type", "application/json")
        .header("x-api-key", apiKey)
        .POST(HttpRequest.BodyPublishers.ofString(gson.toJson(body)))
        .build()
    val response = client.send(request, HttpResponse.BodyHandlers.ofString())
    val data = gson.fromJson(response.body(), JsonObject::class.java)
    check(data.get("result")?.asBoolean == true) { "$path was refused: ${data.get("errors")}" }
    return data
}

fun main() {
    // 1. Find a connected storage by its name
    val storage = call("/DataStorage/List", emptyMap()).getAsJsonArray("storages")
        .map { it.asJsonObject }
        .first { it.get("name").asString == "Studio archive" }

    // 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
    val saved = call(
        "/DataStorage/Set",
        mapOf(
            "scope" to "project",
            "target" to "48211",
            "location" to "istanbul",
            "storageguid" to storage.get("guid").asString,
            "copies" to "all"
        )
    )
    val guid = saved.getAsJsonObject("rule").get("guid").asString
    println("Rule: $guid")

    // 3. Remove the rule again
    call("/DataStorage/Remove", mapOf("guid" to guid))
}
```

### Dart

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

const apiKey = 'YOUR_API_KEY'; // its project needs Full Access
const baseUrl = 'https://api.wiro.ai/v1';

Future<Map<String, dynamic>> call(String path, Map<String, dynamic> body) async {
  final response = await http.post(
    Uri.parse('$baseUrl$path'),
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
    },
    body: jsonEncode(body),
  );
  final data = jsonDecode(response.body) as Map<String, dynamic>;
  if (data['result'] != true) {
    throw Exception('$path was refused: ${data['errors']}');
  }
  return data;
}

Future<void> main() async {
  // 1. Find a connected storage by its name
  final list = await call('/DataStorage/List', {});
  final storages = list['storages'] as List;
  final storage = storages.firstWhere((row) => row['name'] == 'Studio archive');

  // 2. Store the files of one API key's runs in Istanbul, and copy them to that storage
  final saved = await call('/DataStorage/Set', {
    'scope': 'project',
    'target': '48211',
    'location': 'istanbul',
    'storageguid': storage['guid'],
    'copies': 'all',
  });
  print('Rule: ${saved['rule']['guid']}');

  // 3. Remove the rule again
  await call('/DataStorage/Remove', {'guid': saved['rule']['guid']});
}
```
