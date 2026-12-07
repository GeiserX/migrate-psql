<p align="center">
  <img src="docs/images/banner.svg" alt="migrate-psql banner" width="900">
</p>

<h1 align="center">migrate-psql</h1>

<p align="center">A bash script that splits one Cloud SQL PostgreSQL 15 instance into two, database by database, through a clone and a bucket export.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GeiserX/migrate-psql" alt="License"></a>
</p>

---

The script creates the destination instance with Terraform, clones the origin instance, exports each database (the `search` database table by table) to a Cloud Storage bucket, then creates the databases and roles on the destination, imports the dumps and grants read access. Role passwords come from Kubernetes secrets. It needs `gcloud`, `gsutil`, `psql`, `terraform`, `kubectl`, `kubectx`, `kubens`, and your own Terraform config for the destination instance: the repository ships none, and the script runs `terraform init` and `terraform apply` in the directory you start it from.

## Quick start

```bash
curl -O https://raw.githubusercontent.com/GeiserX/migrate-psql/main/migrate-db-cloudsql.sh
$EDITOR migrate-db-cloudsql.sh   # fill in the variables at the top: instances, project, bucket, databases, roles
bash migrate-db-cloudsql.sh      # from the directory that holds your Terraform config
```

This is the record of one migration (a Spring application with a Hibernate Search database), not a general tool: it runs end to end with no confirmation prompts, and the Hibernate tables and sequences near the end are specific to that application. Read it and adapt it before pointing it at a production instance.

## Useful tools & discounts

If you are choosing where your PostgreSQL database moves to, these pair well with migrate-psql:

- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — a Linux VPS to run PostgreSQL yourself; **up to 20% off** your first 12+ month plan (new customers, code `ZETQINFOOMAB`).
- **[Railway](https://railway.com?referralCode=QfZlHJ)** — a managed PostgreSQL database to move to; **$20 credit** when you upgrade to a paid plan.
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](LICENSE)
