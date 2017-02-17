## Upload format

```json
{
    "id": "<upload_id>",
    "region": "eu-west-1",
    "bucket": "useruploadbucket",
    "destinations": [
        {
            "type": "youtube",
            "status": "waiting|upload|transcoding",
            "progress": 25.56,
            "error": "..." // optional
        },
        {
            "type": "s3Bucket",
            "status": "waiting|transcoding",
            "progress": 56.54,
            "error": "..." // optional
        }
    ],
    "parts": [
        {
            "start": 0,
            "end": 265716,
            "key": "uploads/<atom_id>/<upload_id>/0",
            "progress": 2351
        },
        {
            "start": 265716,
            "end": 24617583,
            "key": "uploads/<atom_id>/<upload_id>/1",
            "progress": 2351
        }
    ],
    "credentials": {
        "temporaryAccessId": "...",
        "temporarySecretKey": "...",
        "sessionToken": "...",
        "expiry": 1275617265
    }
}
```

## List uploads for atom

```
GET /api2/atom/<atom_id>/uploads
```

```json
{
    "uploads": [
        ... see format above ...
    ]
}

```

## Start an upload

```
POST /api2/atom/<atom_id>/uploads
```

```json
.. see format above ..
```

## Refresh credentials for an upload

```
POST /api2/atom/<atom_id>/uploads/<upload_id>/credentials
```

```json
{
    "credentials": {
        "temporaryAccessId": "...",
        "temporarySecretKey": "...",
        "sessionToken": "...",
        "expiry": 1275617265
    }
}
```