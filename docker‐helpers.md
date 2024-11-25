## Google

```sh
gcloud components install docker-credential-gcr
```

or
```sh
sudo apt install google-cloud-cli-docker-credential-gcr
```

Configure config file

`docker-credential-gcr configure-docker`

Useful commands:

```sh
PROJECT=$(gcloud config --quiet get-value project)
docker pull
gcr.io/$PROJECT/....
```

## AWS

```sh
curl -sLo ~/dotfiles/bin/docker-credential-ecr-login https://amazon-ecr-credential-helper-releases.s3.us-east-2.amazonaws.com/0.9.0/linux-amd64/docker-credential-ecr-login

chmod +x ~/dotfiles/bin/docker-credential-ecr-login
```

## Pass

```sh
curl -sLo /tmp/docker-credential-pass.tar.gz https://github.com/docker/docker-credential-helpers/releases/download/v0.6.3/docker-credential-pass-v0.6.3-amd64.tar.gz

tar -xvzf /tmp/docker-credential-pass.tar.gz -C /tmp

mv /tmp/docker-credential-pass ~/dotfiles/bin/

chmod +x ~/dotfiles/bin/docker-credential-pass
```
