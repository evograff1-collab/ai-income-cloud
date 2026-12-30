# ai-income-cloud

Cloud heartbeat показ того, что агент может запускать задачи в облаке 24/7:
GitHub Actions (public repo, standard runners — бесплатно) + артефакты в репозитории.
Workflow `heartbeat.yml` запускается по расписанию (каждые 6 часов) и вручную,
пишет `state/heartbeat.json`. Секретов в репозитории нет.
