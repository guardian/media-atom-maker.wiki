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
            "progress": 25.56
        }
    ],
    "parts": [
        {
            "start": 0,
            "end": 265716,
            "key": "uploads/<atom_id>/<upload_id>/0",
            "progress": 34.67
        },
        {
            "start": 265716,
            "end": 24617583,
            "key": "uploads/<atom_id>/<upload_id>/1",
            "progress": 0.00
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