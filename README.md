# k8s-yc-platform

Учебная платформа на Kubernetes в Yandex Cloud, которая поднимается с нуля одной-двумя командами: Terraform → Ansible → kubeadm → GitOps (ArgoCD) → observability.

> **Статус:** 🚧 в работе. Текущий этап: **0** (см. [Roadmap](#roadmap)).

## Зачем этот проект

Пет-проект для отработки эксплуатации Kubernetes. На работе я обслуживаю single-node k3s (Helm, ArgoCD, Traefik, cert-manager, kube-prometheus-stack, Loki, CNPG). Здесь я:

- повторяю этот стек с нуля и автоматизирую его (Terraform + Ansible);
- расширяю его до **multi-node кластера на kubeadm** с отдельной сетью, NLB и CNI;
- отрабатываю эксплуатацию: бэкап и восстановление etcd, апгрейды, drain/PDB, учебные инциденты с постмортемами, базовую безопасность.

Каждое решение записано в [ADR](docs/adr/): что выбрано, какие были альтернативы и почему выбрано именно это.

## Принципы

- **Всё из кода.** Никаких ручных шагов в консоли YC. Если шаг нельзя автоматизировать, он описан в README.
- **Эфемерность.** ВМ прерываемые, каждая сессия заканчивается `terraform destroy`. Пересборка с нуля сама служит проверкой.
- **Идемпотентность.** Повторный прогон Terraform и Ansible ничего не ломает и не меняет без причины.
- **Никаких секретов в репозитории.** Ключи и токены передаются через переменные окружения или в `*.tfvars`, которые не попадают в git.

## Целевая архитектура

```mermaid
flowchart LR
    user([Пользователь]) --> nlb[YC Network Load Balancer]

    subgraph vpc[VPC]
        subgraph subnet[Подсеть + Security Groups]
            cp[Control Plane<br/>kubeadm, etcd]
            w1[Worker 1]
            w2[Worker 2]
        end
    end

    nlb --> w1
    nlb --> w2
    cp --- w1
    cp --- w2

    tfstate[(Object Storage<br/>Terraform remote state)]
```

Внутри кластера:

| Слой | Компоненты |
|---|---|
| Сеть | CNI (Calico или Cilium, см. ADR), Traefik (Gateway API), cert-manager |
| Доставка | ArgoCD (app-of-apps), Helm-чарты |
| Приложение | Node.js API + PostgreSQL (CNPG) |
| Observability | kube-prometheus-stack, Loki + Alloy |
| Безопасность | RBAC, NetworkPolicy, Trivy, kube-bench |

## Структура репозитория

```
.
├── terraform/          # инфраструктура в Yandex Cloud
├── ansible/            # роли: hardening, k3s, подготовка нод, kubeadm
├── k8s/                # Helm-чарты и манифесты ArgoCD (app-of-apps)
├── app/                # Node.js-приложение, Dockerfile, docker-compose
├── docs/
│   ├── adr/            # архитектурные решения
│   └── postmortems/    # разборы учебных инцидентов
└── README.md
```

*(Структура будет уточняться по мере прохождения этапов.)*

## Быстрый старт

> Раздел заполняется по мере готовности этапов.

### Требования

- Аккаунт Yandex Cloud и `yc` CLI
- Terraform
- Ansible
- `kubectl`, `helm`

### Подъём и удаление

```bash
# TODO: команды появятся после закрытия этапа 0
```

## Roadmap

| Этап | Содержание | Срок | Статус |
|---|---|---|---|
| 0 | Terraform: 1 ВМ. Ansible: hardening + k3s | 12.12–19.12 | 🚧 |
| 1 | VPC, подсети, SG, NLB, 3 ВМ, remote state с блокировками. kubeadm 1 CP + 2 воркера, CNI | 20.12–03.01 | ⏳ |
| 2 | Node.js + PostgreSQL → Helm + CNPG. Traefik (Gateway API) + cert-manager. ArgoCD app-of-apps, деплой без простоя | 04.01–24.01 | ⏳ |
| 3 | kube-prometheus-stack, Loki + Alloy. Алерты: OOM, память >90% лимита, деградация выкаток | 25.01–07.02 | ⏳ |
| 4 | Бэкап/восстановление etcd, апгрейд минорной версии, drain + PDB, учебный инцидент и постмортем. NetworkPolicy, Trivy, kube-bench | 08.02–09.03 | ⏳ |

**Отложено:** свой GitLab с раннером, Patroni, service mesh.

## Архитектурные решения (ADR)

| № | Решение | Статус |
|---|---|---|
| — | *пока нет* | — |

## Стоимость

ВМ прерываемые и удаляются после каждой сессии, поэтому расходы ограничены часами практики. NLB и Object Storage тарифицируются отдельно, их стоимость указана в соответствующих ADR.

## Лицензия

MIT