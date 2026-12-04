# Домашнее задание к занятию «Введение в Terraform»

![img_14.png](img_14.png)

## Задание 1

### Согласно файлу .gitignore секретную информацию следует хранить в файле - "personal.auto.tfvars"

### Значение random_password хранится в стэйт-файле в параметре "result": "wmD4k5Q3BYkOKfdF"

### Нашёл ошибки в строках:
### name  = "example_${random_password.random_string_FAKE.resulT}" - лишний кусок "_FAKE", также большая T в result
### resource "docker_container" "1nginx"  - лишняя цифра 1 в имени контейнера
### resource "docker_image"  - тут указан тип ресурса, но не указано его имя

```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
    }
  }
  required_version = ">=1.12.0" /*Многострочный комментарий.
 Требуемая версия terraform */
}
provider "docker" {}

#однострочный комментарий

resource "random_password" "random_string" {
  length      = 16
  special     = false
  min_upper   = 1
  min_lower   = 1
  min_numeric = 1
}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "example_${random_password.random_string.result}"

  ports {
    internal = 80
    external = 9090
  }
}
  
```
```
project@linuxvm:~/Terraform$ terraform apply
random_password.random_string: Refreshing state... [id=none]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # docker_container.nginx will be created
  + resource "docker_container" "nginx" {
      + attach                                      = false
      + bridge                                      = (known after apply)
      + command                                     = (known after apply)
      + container_logs                              = (known after apply)
      + container_read_refresh_timeout_milliseconds = 15000
      + entrypoint                                  = (known after apply)
      + env                                         = (known after apply)
      + exit_code                                   = (known after apply)
      + hostname                                    = (known after apply)
      + id                                          = (known after apply)
      + image                                       = (known after apply)
      + init                                        = (known after apply)
      + ipc_mode                                    = (known after apply)
      + log_driver                                  = (known after apply)
      + logs                                        = false
      + memory_reservation                          = 0
      + must_run                                    = true
      + name                                        = (sensitive value)
      + network_data                                = (known after apply)
      + network_mode                                = "bridge"
      + platform                                    = (known after apply)
      + read_only                                   = false
      + remove_volumes                              = true
      + restart                                     = "no"
      + rm                                          = false
      + runtime                                     = (known after apply)
      + security_opts                               = (known after apply)
      + shm_size                                    = (known after apply)
      + start                                       = true
      + stdin_open                                  = false
      + stop_signal                                 = (known after apply)
      + stop_timeout                                = (known after apply)
      + tty                                         = false
      + wait                                        = false
      + wait_timeout                                = 60

      + healthcheck (known after apply)

      + labels (known after apply)

      + ports {
          + external = 9090
          + internal = 80
          + ip       = "0.0.0.0"
          + protocol = "tcp"
        }
    }

  # docker_image.nginx will be created
  + resource "docker_image" "nginx" {
      + id           = (known after apply)
      + image_id     = (known after apply)
      + keep_locally = true
      + name         = "nginx:latest"
      + repo_digest  = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

docker_image.nginx: Creating...
docker_image.nginx: Creation complete after 1s [id=sha256:165ddde8751e75a1c907d24ef10d9f6deb08b57e0fe56caf67512486aff76d82nginx:latest]
docker_container.nginx: Creating...
docker_container.nginx: Creation complete after 1s [id=52d17dbe0214eda48569ee55a2bbd5fee597cbe1e8bcb993529e9af82a0f2946]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
project@linuxvm:~/Terraform$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
52d17dbe0214   165ddde8751e   "/docker-entrypoint.…"   7 seconds ago   Up 7 seconds   0.0.0.0:9090->80/tcp   example_wmD4k5Q3BYkOKfdF
```
```
project@linuxvm:~/Terraform$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
6330d5458bb8   165ddde8751e   "/docker-entrypoint.…"   4 seconds ago   Up 3 seconds   0.0.0.0:9090->80/tcp   hello_world
```
### Автоматический аппрув изменений не предоставляет план того, что будет изменено. В итоге можно получить пересозданный контейнер с потерей данных при простой замене имени, таким образом могут быть удалены или пересозданы важные элементы инфраструктуры. Но, авто-аппрув может пригодиться в скриптах автоматизации, где некому подтвердить план.

```
  GNU nano 7.2                                                                terraform.tfstate                                                                         
{
  "version": 4,
  "terraform_version": "1.17.2",
  "serial": 13,
  "lineage": "4dd37cd8-7a66-5a94-b110-cc00a6e99a62",
  "outputs": {},
  "resources": [],
  "check_results": null
}
```
### Виновником того, что образ остался неудалённым является параметр keep_locally = true в блоке кода:
```
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
```
### Соответствующий отрывок из документации - keep_locally (Boolean) If true, then the Docker image won't be deleted on destroy operation. If this is false, it will delete the image from the docker local storage on destroy operation.