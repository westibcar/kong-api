# Laboratório Kong + Kubernetes

Base para aprender API Gateway com a aplicação `uday-app`, usando Argo CD,
Istio e o Prometheus já existentes. Esta é uma configuração de **laboratório**,
não uma configuração pronta para produção.

## Arquitetura

```text
cliente
  -> Istio ingressgateway (192.168.1.20)
  -> Gateway / VirtualService: kong.uday.corp
  -> Service ClusterIP do Kong
  -> Kong Ingress Controller + Kong Gateway (DB-less)
  -> Service backend-service.uday-app:8000
```

O ingress controller observa recursos Kubernetes e configura o Kong; não é
uma etapa adicional no caminho de cada requisição. O Ingress é criado em
`uday-app` porque o Service referenciado deve estar no mesmo namespace.
`kong.uday.corp` é separado de `site.uday.corp`: a rota atual não é alterada.
O Kong não usa o PostgreSQL da aplicação nem cria outro banco.

O gateway usa uma única réplica, sem TLS ou autenticação adicional. Ele não
deve ser exposto à internet; o hostname também expõe `/docs`, `/openapi.json`
e outras rotas do backend que não tenham proteção própria.
Os listeners usam apenas IPv4, pois o nó testado não aceita sockets IPv6.
O webhook de admissão do Kong está desativado para evitar criar um webhook
que intercepte recursos do cluster inteiro neste primeiro laboratório.

## Arquivos

- `kong/values.yaml`: opções do chart oficial.
- `argocd/kong.yaml`: instalação do chart e suas CRDs, fixado na versão 3.4.1.
- `argocd/laboratorio.yaml`: Application separada para rotas e métricas.
- `laboratorio/`: Gateway e VirtualService Istio, Ingress do backend e plugin
  Prometheus.

As Applications não possuem sincronização automática: revise e sincronize
manualmente. O chart usa o Kong Gateway 3.9 e o controller 3.5 por padrão;
avalie atualizações e compatibilidade antes de utilizar fora do laboratório.

## Implantação com Argo CD

Nenhuma alteração no cluster é feita apenas por criar estes arquivos.

1. Os arquivos apontam para `https://github.com/westibcar/kong-api.git`,
   branch `main`. Envie as alterações a essa branch antes de sincronizar.
   O Argo CD precisa ter acesso ao repositório Git e a
   `https://charts.konghq.com`. Se usar outro repositório ou branch, ajuste
   ambos os arquivos em `argocd/`.
2. No contexto correto, crie e sincronize primeiro a Application do Kong:

   ```bash
   kubectl config current-context
   kubectl apply -f argocd/kong.yaml
   ```

   No Argo CD, sincronize `kong` e espere ficar `Synced` e `Healthy`.
   Confira também:

   ```bash
   kubectl -n kong get deploy,pods,svc
   kubectl get ingressclass kong-lab
   kubectl get crd kongclusterplugins.configuration.konghq.com
   ```

3. Só depois de as CRDs estarem disponíveis, crie e sincronize a segunda
   Application:

   ```bash
   kubectl apply -f argocd/laboratorio.yaml
   ```

   Sincronize `kong-lab-rotas` no Argo CD. Ela gerencia recursos em
   `kong`, `uday-app`, `istio-system` e um recurso de escopo de cluster:
   o projeto e as permissões do Argo CD devem permitir esses destinos.
   A Application existente `uday-app` não é modificada.
4. Configure o DNS local para `kong.uday.corp` apontar para o IP atual do
   `istio-ingressgateway`, ou teste sem mudar DNS conforme abaixo. Não faça
   alterações no DNS público.

## Testes

Confira o IP de ingresso, pois ele pode mudar:

```bash
kubectl -n istio-system get svc istio-ingressgateway
kubectl -n uday-app get ingress kong-lab-uday-backend
curl -i --resolve kong.uday.corp:80:192.168.1.20 http://kong.uday.corp/openapi.json
curl -i --resolve kong.uday.corp:80:192.168.1.20 http://kong.uday.corp/docs
```

Substitua `192.168.1.20` se o Service mostrar outro endereço. O esperado é a
resposta do backend, não a página do frontend. A URI é preservada. Teste a
rota antiga `site.uday.corp` separadamente para confirmar que continua igual.
Se houver proxy HTTP configurado no cliente, use `curl --noproxy '*'` nos
testes locais.

Se não funcionar, examine `kubectl -n kong logs deploy/kong-kong -c
ingress-controller`, `kubectl -n kong logs deploy/kong-kong -c proxy`,
os eventos do Ingress e o estado de sincronização das Applications.

## Kong Manager experimental

O Manager está disponível em `http://kong-manager.uday.corp` e usa a Admin API
em `http://kong-admin.uday.corp`. Configure os dois nomes no DNS interno para
o IP do `istio-ingressgateway` (atualmente `192.168.1.20`). Ambos também são
acessíveis pelos Services ClusterIP dentro do cluster.

**Atenção:** por escolha para este laboratório, os dois endpoints usam HTTP
sem autenticação. Qualquer cliente capaz de alcançá-los pode ler dados
administrativos e usar a Admin API para substituir a configuração inteira,
inclusive com `POST /config`. Não há política de rede nesta configuração:
não publique esses endpoints na internet e use-os somente em uma rede confiável.
Antes de qualquer uso real, proteja a Admin API e o Manager com autenticação,
autorização, TLS e restrições de rede.

O Kong não garante a compatibilidade do Manager com DB-less. A interface pode
apresentar dados incompletos; não é possível criar, editar ou excluir entidades
pelo Manager nesse modo. O Kubernetes e o Git permanecem a fonte de verdade:
altere os manifests e sincronize pelo Argo CD.

## Observabilidade

O Prometheus existente descobre Services com anotações `prometheus.io/*`.
O Service `kong-lab-metrics` aponta para a porta de status 8100 de cada pod;
o plugin global, limitado à classe `kong-lab`, disponibiliza as métricas.
Após gerar tráfego, verifique em **Status > Targets** do Prometheus se o
target está `UP` e consulte:

```promql
sum(rate(kong_http_requests_total[5m])) by (code)
```

No Grafana, é possível importar o dashboard oficial Kong 7424 e selecionar
o datasource Prometheus existente. Os logs do Kong vão para stdout/stderr;
consulte-os com `kubectl logs` ou na stack de logs, se ela coletar o namespace.

O tráfego passa pelo ingressgateway do Istio, mas atualmente `uday-app` não
tem sidecar e o Kong não é injetado na malha nesta primeira etapa. Por isso,
Kiali não mostrará o caminho completo como serviços da malha. O Jaeger está
instalado, porém a configuração de tracing, amostragem e propagação entre
Istio, Kong e backend não foi implementada nem validada aqui. Injeção de
sidecars, mTLS e tracing ponta a ponta devem ser uma etapa própria, testada
antes de alterar os workloads existentes.

## Ideias para as próximas aulas

1. Fluxo HTTP e diferença entre ingress, API gateway e service mesh.
2. Plugins de autenticação e rate limiting em rotas isoladas, usando Secrets.
3. Tracing distribuído e propagação de contexto até o Jaeger.
4. mTLS, TLS externo, políticas de acesso e proteção da API administrativa.
5. Métricas, dashboards, alertas, disponibilidade e upgrade de versões.

Referências: [chart Kong](https://github.com/Kong/charts/tree/main/charts/kong),
[Kong Ingress Controller](https://developer.konghq.com/kubernetes-ingress-controller/),
[plugin Prometheus](https://developer.konghq.com/plugins/prometheus/) e
[Argo CD múltiplas fontes](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/).
