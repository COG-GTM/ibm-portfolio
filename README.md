<!--
       Copyright 2017-2021 IBM Corp All Rights Reserved
       Copyright 2022-2023 Kyndryl Corp, All Rights Reserved

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->


This microservice manages a *stock portfolio*.  The data is backed by two relational database
(such as **DB2**, **PostgreSQL** or **MS SQL Server**) tables, communicated with via *JDBC*.
The following operations are available:

`GET /` - gets summary data for all portfolios.

`POST /{owner}` - creates a new portfolio for the specified owner.

`GET /{owner}` - gets details for the specified owner.

`PUT /{owner}` - updates the portfolio for the specified owner (by adding a stock).

`DELETE /{owner}` - removes the portfolio for the specified owner.

`GET /{owner}/returns` - gets the return on investment for this portfolio.

`POST /{owner}/feedback` - submits feedback (to the Watson Tone Analyzer)

All operations return *JSON*.  A *portfolio* object contains fields named *owner*, *total*, *loyalty*, *balance*,
*commissions*, *free*, *sentiment*, and *nextCommission*, plus an array of *stocks*.  A *stock* object contains
fields named *symbol*, *shares*, *commission*, *price*, *total*, and *date*.  The only operation that takes any
query params is the `PUT` operation, which expects params named *symbol* and *shares*.  Also, the `feedback`
operation takes a JSON object in the http body, with a single field named *text*.

For example, doing a `PUT http://localhost:9080/portfolio/John?symbol=IBM&shares=123` (against a freshly
created portfolio for *John*) would return *JSON* like `{"owner": "John", "total": 19120.35, "loyalty": "Bronze",
"balance": 40.01, "commissions": 9.99, "free": 0, "sentiment": "Unknown", "nextCommission": 8.99, "stocks":
[{"symbol": "IBM", "shares": 123, "commission": 9.99, "price": 155.45, "total": 19120.35, "date": "2017-06-26"}]}`.

The above REST call would also add a row to the Stocks table via a SQL statement like `INSERT INTO Stock
(owner, symbol, shares, price, total, dateQuoted) VALUES ('John', 'IBM', 123, 155.45, 19120.35, '2017-06-26')`,
and would update the corresponding row in the Portfolio table via a SQL statement like
`UPDATE Portfolio SET total = 19120.35, loyalty = 'Bronze' WHERE owner = 'John'`.

The code should work with any *JDBC* provider.  It has been tested with **DB2**, **PostgreSQL**, **MS SQL Server**,
and with **Derby**.  Changing providers simply means updating the *Dockerfile* to copy the *JDBC* jar file into the
Docker image, and updating the *server.xml* to reference it and specify any database-specific settings.  No *Java*
code changes are necessary when changing *JDBC* providers.  The database can either be another pod in the same
*Kubernetes* environment, or running on "bare metal" in a traditional on-premises environment, or, *preferably*, it
could be a database-as-a-service in your preferred hyperscaler.  Endpoint and credential info is specified in the
*Kubernetes* secret and made available as environment variables to the *server.xml* of **Open Liberty**.  See the
*manifests/portfolio-values.yaml* for details.

### Prerequisites for ICP Deployment
 This project requires five secrets in the `stock-trader` namespace: `jwt`, `db2`, `mq`, `watson` and `kafka`
 (*manifests/portfolio-values.yaml* reads them; the pod can't start without the first four, and the *Portfolio* app
 fails to start with `SRCFG02001: Failed to Inject @ConfigProperty for key KAFKA_ADDRESS` unless `kafka` has a
 non-empty `address`).  You can get the DB2 values from inspecting your DB2 secrets.  The `db2`, `mq` and `watson` secrets
 hold passwords, so create them from an env file (one `key=value` per line, keys as listed in each comment) rather than
 `--from-literal`, which puts the password in your shell history and the process list.  Keep the env files private (`chmod 600`) and
 delete them once the secrets exist.
  ```bash
  kubectl create namespace stock-trader

  kubectl create secret generic jwt -n stock-trader --from-literal=audience=stock-trader --from-literal=issuer=http://stock-trader.ibm.com
  
  # keys: id, pwd, host (DB2 service name, as <SVC>.<NAMESPACE>.svc if DB2 isn't in stock-trader), port (50000), db (trader DB name)
  # e.g. id=db2inst1, host=trader-ibm-db2oltp-dev, db=trader
  kubectl create secret generic db2 -n stock-trader --from-env-file=<DB2_ENV_FILE>

  # keys: id, pwd, host, port, channel, queue-manager, queue
  kubectl create secret generic mq -n stock-trader --from-env-file=<MQ_ENV_FILE>

  # keys: url, pwd (id is optional)
  kubectl create secret generic watson -n stock-trader --from-env-file=<WATSON_ENV_FILE>

  kubectl create secret generic kafka -n stock-trader --from-literal=address=<KAFKA_BOOTSTRAP_ADDRESS>
  ```

  The DB2 database also needs the *Portfolio* tables and the stored procedures for loyalty levels and commissions.
  Load them in this order from a DB2 command line where the database is cataloged, for example as `db2inst1` inside
  the DB2 pod (`kubectl exec -it <DB2_POD> -n <DB2_NAMESPACE> -- su - db2inst1`) after copying both files there.  Connect
  as the `id` from the `db2` secret so the objects land in the schema *Portfolio* uses.  That account needs authority to
  create tables and procedures (`db2inst1` in the example has it).  Leaving off `using <PASSWORD>` makes `db2` prompt for
  the password, which keeps it out of your shell history:
  ```bash
  db2 connect to <TRADER_DB_NAME> user <DB2_USERNAME>
  db2 -tf createTables.ddl
  db2 -td@ -f stored-procs.ddl
  ```
  
  *Portfolio* gets prices from the *stock-quote* microservice at `http://stock-quote-service:9080/stock-quote` (set in
  *src/main/liberty/config/jvm.options*), so deploy *stock-quote* in the `stock-trader` namespace too.  Its
[chart values](https://github.com/IBMStockTrader/stock-quote/blob/master/manifests/stock-quote-values.yaml) also read
`REDIS_URL` from a `redis` secret (key `url`), so create that secret before deploying it.  Without it,
  portfolio prices and totals are stale or wrong, and new trades get commissions computed on a zero trade value.

  You'll also need to enable login to the IBM Cloud Private internal Docker registry by following [these steps]
  (https://www.ibm.com/support/knowledgecenter/en/SSBS6K_2.1.0/manage_images/configuring_docker_cli.html).  Don't 
  forget to restart Docker after adding your cert.  On macOS you can restart Docker by running:
  ```bash
  osascript -e 'quit app "Docker"'
  open -a Docker
  ```
 
 ### Build and Deploy to ICP
Building requires a Java 17 JDK, Maven 3.9 or later (tested with 3.9.9; the Maven 3.8.7 package from Ubuntu 24.04's
`apt` fails during `mvn package` with `NoClassDefFoundError: org/eclipse/aether/repository/RepositoryUriUtils`) and
Docker. Deploying with the commands below requires Helm 3.

To build `portfolio` clone this repo and run:
```bash
mvn package
docker build -t portfolio:latest -t <ICP_CLUSTER>.icp:8500/stock-trader/portfolio:latest .
docker tag portfolio:latest <ICP_CLUSTER>.icp:8500/stock-trader/portfolio:latest
docker push <ICP_CLUSTER>.icp:8500/stock-trader/portfolio:latest
```

Use the *Open Liberty* helm chart to deploy the *Portfolio* microservice to ICP:
```bash
helm repo add ibm-charts https://raw.githubusercontent.com/IBM/charts/master/repo/stable/
helm install <RELEASE_NAME> ibm-charts/ibm-websphere-liberty -f <VALUES_YAML> --namespace stock-trader \
  --set image.repository=<ICP_CLUSTER>.icp:8500/stock-trader/portfolio --set ingress.enabled=false
```

If an older Helm 2 release still owns `portfolio-service` in `stock-trader`, Helm 3 refuses to install over it, so remove the
old release first.  Converting it with [helm-2to3](https://github.com/helm/helm-2to3) doesn't help on Kubernetes 1.22+:
the converted release still lists the chart's `extensions/v1beta1` Ingress, so `helm upgrade` fails too.

`image.repository` in *manifests/portfolio-values.yaml* points to the Docker Hub image (`ibmstocktrader/portfolio`), so
the `--set image.repository=...` override is what makes the release run the image you just pushed.  The chart's
service account pulls with the image pull secret `sa-stock-trader`, which the chart doesn't create.  If your registry
needs credentials, create it first with `kubectl create secret docker-registry sa-stock-trader -n stock-trader ...`
(or create one under another name and add `--set image.pullSecret=<PULL_SECRET>`), or the pod stays in
`ImagePullBackOff`.  The chart renders
an `extensions/v1beta1` Ingress, which Kubernetes 1.22 and later reject (`no matches for kind "Ingress" in version
"extensions/v1beta1"`), so `--set ingress.enabled=false` is needed there.  Older ICP clusters accept it, but its
`rewrite-target: /` annotation sends `/portfolio` requests to `/`, outside the app's `/portfolio` context root, so the
Ingress route doesn't reach *Portfolio* either way.  Use the `NodePort` service instead.  The chart's install notes look up a service named `<RELEASE_NAME>-stock-trader`, but the
values file names it `portfolio-service`, so get the HTTPS (9443) node port with the command below and call
`https://<NODE_IP>:<NODE_PORT>/portfolio`.  The bundled certificate is self-signed, doesn't name the node IP, and its
private key is in this repository, so clients can't verify the service until it serves a certificate issued for your
hosts.  Every endpoint needs an `Authorization: Bearer <JWT>` header with a token signed by the
`jwtSigner` key in the Liberty truststore (`defaultTrustStore`) and matching the `jwt` secret's issuer and audience; otherwise *Portfolio*
answers `401`.  *Portfolio* only checks tokens and has no endpoint that issues them, and this chart deploys only *Portfolio*.
The Stock Trader [trader](https://github.com/IBMStockTrader/trader) front end issues one at login (Liberty `jwtSso`,
signed with its own `jwtSigner` key) and stores it in the `JWT` cookie, so deploy it with the same keystore and `jwt`
values (its [chart values](https://github.com/IBMStockTrader/trader/blob/master/manifests/trader-values.yaml) enable the
same `extensions/v1beta1` Ingress, so add `--set ingress.enabled=false` on Kubernetes 1.22+), log in, and send that cookie's value as the `Bearer` token.  `web.xml` allows reads for `StockViewer` or `StockTrader` and writes for `StockTrader` only, but
`server.xml` grants `StockTrader` to every authenticated user, so any valid token can write:
```bash
kubectl get service portfolio-service --namespace stock-trader -o jsonpath="{.spec.ports[0].nodePort}"
```

In practice this means you'll run something like:
```bash
docker build -t portfolio:latest -t mycluster.icp:8500/stock-trader/portfolio:latest .
docker tag portfolio:latest mycluster.icp:8500/stock-trader/portfolio:latest
docker push mycluster.icp:8500/stock-trader/portfolio:latest

helm repo add ibm-charts https://raw.githubusercontent.com/IBM/charts/master/repo/stable/
helm install portfolio ibm-charts/ibm-websphere-liberty -f manifests/portfolio-values.yaml --namespace stock-trader \
  --set image.repository=mycluster.icp:8500/stock-trader/portfolio --set ingress.enabled=false
```

Note that nowadays, we tend to use the operator, in the sibling *stocktrader-operator* repository, to deploy
the entire Stock Trader application as a whole (to AKS, EKS, GCP, IKS, OCP, or TKG), instead of deploying the
microservices one by one.  See the readme in the operator repo for more details.



