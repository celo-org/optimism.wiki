A basic OP rollout testnet requires 4 L1 addresses and their private keys when setting up the chain:

The **Admin** address has the ability to upgrade contracts.
The **Batcher** address publishes Sequencer transaction data to L1.
The **Proposer** address publishes L2 transaction results (state roots) to L1.
The **Sequencer** address signs blocks on the p2p network.

For the address and private key generation, we will use [Foundry's cast CLI](https://book.getfoundry.sh/cast/). For storing the addresses and private keys we will use [cLabs Akeyless](https://ui.gateway.akeyless.celo-networks-dev.org/).

## Step-by-step guide

### Using Kubernetes

⚠️ For this, you'll need access to a K8S cluster and escalate to an Akeyless role that allows you to create pods and exec into pods !!

1. Create a pod that uses the `foundry` Docker image:
```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: foundry
  name: foundry
  namespace: default
spec:
  containers:
  - image: ghcr.io/foundry-rs/foundry@sha256:d2007b8cbcd72bcc961cf9d889c621f198483f74985a3fe75e6f5499dd35a1fd
    name: foundry
    command: [ "/bin/sh", "-c", "--" ]
    args: [ "while true; do echo hola && sleep 30; done;" ]
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
EOF
```

2. Wait till the pod is `Running``
```bash
kubectl get po foundry -n default
NAME      READY   STATUS    RESTARTS   AGE
foundry   1/1     Running   0          59s
```

3. Exec into the pod
```bash
kubectl exec -it foundry -n default -- sh
/ #
```

4. Execute `cast` to create the 4 addresses
```bash
/ # cast wallet new -n 4
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
/ # exit
```

5. Copy the generated addresses and private keys to Akeyless as Static Secrets. For example, current secrets for Alfajores are at folder `/static-secrets/devops-circle/alfajores/op-testnet-alfajores/`:

![Screenshot 2024-05-15 at 15 06 54](https://github.com/celo-org/optimism/assets/35505302/982dd962-edab-4cb6-a2e2-ee4663a5f8a6)

![Screenshot 2024-05-15 at 15 14 14](https://github.com/celo-org/optimism/assets/35505302/5fc73db0-c3f6-47c1-8bbe-83ca921a8df8)

![Screenshot 2024-05-15 at 15 15 00](https://github.com/celo-org/optimism/assets/35505302/84b19844-924d-4a09-9a2f-012dac2a6416)

![Screenshot 2024-05-15 at 15 15 17](https://github.com/celo-org/optimism/assets/35505302/0e0eea5b-880b-4318-9405-96cda9b3b95d)

6. Clean up the `foundry` pod
```bash
kubectl delete po foundry -n default
pod "foundry" deleted
```

### Using Docker locally

⚠️ For this, you'll need Docker installed. Foundry book has a great [guide](https://book.getfoundry.sh/tutorials/foundry-docker).

⚠️ Also, foundry image is not available for `linux/arm64/v8` platform, so this doesn't work on a macOS M1

1. Execute the foundry Docker image locally
```bash
docker run --entrypoint=/bin/sh -it ghcr.io/foundry-rs/foundry:master
/ #
```

2. Execute `cast` to create the 4 addresses
```bash
/ # cast wallet new -n 4
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
Successfully created new keypair.
Address:     <ADDRESS>
Private key: <P_KEY>
/ # exit
```

3. Copy the generated addresses and private keys to Akeyless as Static Secrets. For example, current secrets for Alfajores are at folder `/static-secrets/devops-circle/alfajores/op-testnet-alfajores/` (see point 5. above)

## Akeyless Permissions

Permissions for a cluster to access secrets from Akeyless is controlled through the [celo-org/akeyless](https://github.com/celo-org/akeyless) repository.

For a cluster to have access to secrets, the path to those secrets has to be included in the `kubernetes_clusters_and_paths` variable, in the corresponding `"<PROJECT_ID>_<CLUSTER_NAME>_<CLUSTER_LOCATION>:external-secrets"` list. For example, [this line](https://github.com/celo-org/akeyless/blob/a4fe0349c367c69dd81302bc3bbd45b6dcb8ab35/terraform-config/access-roles/terraform.tfvars#L181C5-L181C69) gives access to `alfajores` cluster to secrets at path `"/static-secrets/devops-circle/alfajores/op-testnet-alfajores/*"`
