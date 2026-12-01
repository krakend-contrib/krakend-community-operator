# Support

The Community Kubernetes Operator for KrakenD is a **community project**. It
is **not developed, maintained or supported by KrakenD**, and it is not part
of KrakenD Enterprise.

- **Questions, bugs and feature requests about the operator:** open an
  [issue](https://github.com/krakend-contrib/krakend-community-operator/issues) in this
  repository. Answers come from the project's maintainers and community, on a
  best-effort basis, with no SLA.
- **KrakenD Enterprise customers:** your support contract covers the KrakenD
  API Gateway, not this operator. Please don't open KrakenD support tickets
  about the operator, its Custom Resources or its Helm chart. If you can
  reproduce a problem with KrakenD itself, outside the operator (a plain
  `krakend.json` and the official image), that is a KrakenD question and your
  usual support channel applies.
- **Security issues in the operator:** report them privately to the
  maintainers through
  [GitHub private vulnerability reporting](https://github.com/krakend-contrib/krakend-community-operator/security/advisories/new),
  not in a public issue.

KrakenD's recommended way to run the gateway on Kubernetes is a single
versioned configuration, checked in CI and shipped in an immutable image. See
[Deploying KrakenD on Kubernetes](https://www.krakend.io/docs/deploying/kubernetes/).
