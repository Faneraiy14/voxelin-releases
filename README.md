# Voxelin — готові збірки

Тут лежать лише готові релізи гри Voxelin (Windows і Linux, потрібна Java 21) — без вихідного коду.

Частина [Nyxilum](https://github.com/Faneraiy14/portfolio/blob/main/NYXILUM.uk.md) — мого особистого бренду програм.

- Сторінка гри й усі версії: https://flhub.luchezarikcentr.com/voxelin
- Остання версія одним посиланням: https://flhub.luchezarikcentr.com/voxelin/download (конкретна: `/voxelin/download/1.2.0`)
- Список версій для програм (як version_manifest у Mojang): https://flhub.luchezarikcentr.com/voxelin/versions.json
- Або сторінка [Releases](../../releases)

## Сервер у Docker

Тека [`docker/`](docker) — образ, який сам бере потрібну версію за списком і перевіряє sha256:

```sh
docker build -t voxelin-server https://github.com/Faneraiy14/voxelin-releases.git#main:docker
docker run -dit --name voxelin -p 24555:24555 -v voxelin-data:/data voxelin-server --world Острів --survival
docker logs voxelin      # код запрошення
docker attach voxelin    # консоль (вийти, не зупиняючи: Ctrl+P, Ctrl+Q)
docker stop voxelin      # світ зберігається
```

**На хостингу фіксуй версію:** `--build-arg VERSION=1.3.1` (сервер є з 1.2.0). Без неї береться найновіша — зручно для першого запуску, але перезбірка тихо підніме сервер на нову версію.

Сервер сам не оновлюється: з 1.3.1 він раз на 12 год (і командою `update`) пише в лог «Є оновлення» — чи зайдуть гравці з новою грою, чи підійдуть моди, що змінилось несумісно. Вимкнути: `update-check=false` у `server.properties`. Перед першим відкриттям світу новою версією копія світу кладеться в `/data/backups/`.

 Пам'ять: `-e JAVA_OPTS=-Xmx4G`. Або `docker compose up -d` з [`docker/docker-compose.yml`](docker/docker-compose.yml).
