# CSC418 Final Lab Exam — ShopCalc

Java 17 / Maven HTTP calculator with Docker, CI, Jenkins, Ansible and Prometheus starter configuration.

## Run locally

```bash
mvn clean verify
REG_NO=FA23-BSE-133 java -jar target/shopcalc.jar
```

On Windows PowerShell:

.
.....
```powershell
$env:REG_NO = "FA23-BSE-133"
java -jar target/shopcalc.jar
```

Endpoints (query parameters required for calculations):

- `GET /`
- `GET /health`
- `GET /add?a=8&b=2`
- `GET /subtract?a=8&b=2`
- `GET /multiply?a=8&b=2`
- `GET /divide?a=8&b=2`
- `GET /score?a=8&b=2`
- `GET /metrics`

## R1 score formula

This starter implements the following explicit example formula:

`score = (a * 3 + b * 8 + lastThreeRegDigits) mod 100`

The final three numeric digits are extracted from `REG_NO`. If `REG_NO` is unset or contains no digits, the personal number is zero. **If your exam paper/instructor specifies a different personal formula, replace this formula in `App.score()` before submission.**

## Docker

```bash
docker build -t shopcalc .
docker run --rm -p 8080:8080 -e REG_NO=FA23-BSE-133 shopcalc
```

## GitHub Actions

The workflow at `.github/workflows/ci.yml` runs Maven verification and builds the Docker image on pushes and pull requests.

## Jenkins

The `Jenkinsfile` assumes Jenkins tools named `jdk17` and `maven3` are configured, plus a working Docker CLI/daemon.

## Ansible

Install the `community.docker` collection, then run from the repository root:

```bash
ansible-galaxy collection install community.docker
REG_NO=FA23-BSE-123 ansible-playbook -i ansible/inventory.ini ansible/deploy.yml
```

The playbook targets localhost by default. Adjust `ansible/inventory.ini` for a remote host.

## Prometheus

`prometheus/prometheus.yml.template` is a scrape configuration template. Replace the target hostname if your deployment uses a different service name. Load `prometheus/alert-rules.yml` using your Prometheus rule configuration.
