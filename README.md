# terraform-cloudflare-lz-notifications

Notification policies and the webhook destinations they send to.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `notifications` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "notifications" {
  source  = "CloudflareLandingZone/lz-notifications/cloudflare"
  version = "~> 1.0"

  account_id = "0123456789abcdef0123456789abcdef"

  webhooks = {
    ops_receiver = { name = "Example ops receiver" }
  }

  webhook_urls = {
    ops_receiver = "https://alerts.example.com/cloudflare"
  }

  webhook_secrets = {
    ops_receiver = "placeholder-not-a-real-secret"
  }

  policies = {
    # Account-wide, email only.
    incidents = {
      name             = "Cloudflare incidents"
      alert_type       = "incident_alert"
      email_recipients = ["noc@example.com"]
      filters = {
        incident_impact = ["INCIDENT_IMPACT_MAJOR", "INCIDENT_IMPACT_CRITICAL"]
      }
    }

    # Scoped to one zone by ID, sent to the webhook declared above.
    origin_errors = {
      name           = "Origin error rate (example.com)"
      alert_type     = "http_alert_origin_error"
      alert_interval = "1h"
      email_recipients = [
        "noc@example.com",
      ]
      webhook_keys = ["ops_receiver"]
      filters = {
        zones = ["fedcba9876543210fedcba9876543210"]
      }
    }
  }
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
