# chatwire-ntfy

Push notifications via [ntfy.sh](https://ntfy.sh) (or any self-hosted ntfy server) for [chatwire](https://github.com/allenbina/chatwire).

## Installation

```bash
pipx inject chatwire chatwire-ntfy
```

Then restart chatwire. A **ntfy notifications** accordion section will appear in the web Settings page automatically.

## Configuration

| Field | Default | Description |
|---|---|---|
| server_url | `https://ntfy.sh` | Base URL of the ntfy server |
| topic | *(required)* | ntfy topic name to publish to |
| auth_token | *(optional)* | Bearer token for access-controlled servers |
| notify_mode | `all` | `all` or `whitelist_only` |
| include_body | `true` | Include message text in the notification |

Subscribe to the same topic in the [ntfy app](https://ntfy.sh/#apps) (iOS / Android / web) to receive notifications.

## License

MIT
