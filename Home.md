
## Build image for stackube

```sh
# Switch to stackube branch.
make containers REGISTRY=stackube VERSION=1.14.4
make push REGISTRY=stackube VERSION=1.14.4
```

## Deployment

Since networks crossing namespaces are isolated, kube-dns should be deployed in each namespaces. e.g. in namespace `alice`:

```yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  labels:
    k8s-app: kube-dns
  name: kube-dns
  namespace: alice
spec:
  replicas: 1
  selector:
    matchLabels:
      k8s-app: kube-dns
  strategy:
    rollingUpdate:
      maxSurge: 10%
      maxUnavailable: 0
    type: RollingUpdate
  template:
    metadata:
      annotations:
        scheduler.alpha.kubernetes.io/critical-pod: ""
      creationTimestamp: null
      labels:
        k8s-app: kube-dns
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: beta.kubernetes.io/arch
                operator: In
                values:
                - amd64
      containers:
      - args:
        - --domain=cluster.local.
        - --dns-port=10053
        - --namespace=alice
        - --config-dir=/kube-dns-config
        - --v=2
        env:
        - name: PROMETHEUS_PORT
          value: "10055"
        image: stackube/k8s-dns-kube-dns-amd64:1.14.4
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 5
          httpGet:
            path: /healthcheck/kubedns
            port: 10054
            scheme: HTTP
          initialDelaySeconds: 60
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 5
        name: kubedns
        ports:
        - containerPort: 10053
          name: dns-local
          protocol: UDP
        - containerPort: 10053
          name: dns-tcp-local
          protocol: TCP
        - containerPort: 10055
          name: metrics
          protocol: TCP
        readinessProbe:
          failureThreshold: 3
          httpGet:
            path: /readiness
            port: 8081
            scheme: HTTP
          initialDelaySeconds: 3
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 5
        resources:
          limits:
            cpu: 100m
            memory: 128Mi
          requests:
            cpu: 100m
            memory: 70Mi
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /kube-dns-config
          name: kube-dns-config
      - args:
        - -v=2
        - -logtostderr
        - -configDir=/etc/k8s/dns/dnsmasq-nanny
        - -restartDnsmasq=true
        - --
        - -k
        - --cache-size=1000
        - --log-facility=-
        - --server=/cluster.local/127.0.0.1#10053
        - --server=/in-addr.arpa/127.0.0.1#10053
        - --server=/ip6.arpa/127.0.0.1#10053
        image: stackube/k8s-dns-dnsmasq-nanny-amd64:1.14.4
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 5
          httpGet:
            path: /healthcheck/dnsmasq
            port: 10054
            scheme: HTTP
          initialDelaySeconds: 60
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 5
        name: dnsmasq
        ports:
        - containerPort: 53
          name: dns
          protocol: UDP
        - containerPort: 53
          name: dns-tcp
          protocol: TCP
        resources:
          limits:
            cpu: 150m
            memory: 128Mi
          requests:
            cpu: 150m
            memory: 20Mi
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /etc/k8s/dns/dnsmasq-nanny
          name: kube-dns-config
      - args:
        - --v=2
        - --logtostderr
        - --probe=kubedns,127.0.0.1:10053,kubernetes.alice.svc.cluster.local,5,A
        - --probe=dnsmasq,127.0.0.1:53,kubernetes.alice.svc.cluster.local,5,A
        image: stackube/k8s-dns-sidecar-amd64:1.14.4
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 5
          httpGet:
            path: /metrics
            port: 10054
            scheme: HTTP
          initialDelaySeconds: 60
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 5
        name: sidecar
        ports:
        - containerPort: 10054
          name: metrics
          protocol: TCP
        resources:
          limits:
            cpu: 150m
            memory: 128Mi
          requests:
            cpu: 10m
            memory: 20Mi
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: Default
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
      tolerations:
      - effect: NoSchedule
        key: node-role.kubernetes.io/master
      - key: CriticalAddonsOnly
        operator: Exists
      volumes:
      - configMap:
          defaultMode: 420
          name: kube-dns
          optional: true
        name: kube-dns-config
```

## Notes

- Must stop kube-proxy on the host
- Must start stackube-proxy, if not, fix manually by running following commands

```sh
# dns service
k8s_ns="alice"
netns="qrouter-a42fd28e-fc91-49c9-87e6-04f9e094dc12"
podIP=$(kubectl -n ${k8s_ns} get pod -l k8s-app=kube-dns -o=jsonpath='{.items[0].status.podIP}')
ip netns exec $netns iptables -t nat -I PREROUTING -d 10.96.0.10 -p tcp -m comment --comment "default/dns: cluster IP" -m tcp --dport 53 -m statistic --mode random --probability 1.0 -j DNAT --to-destination $podIP:53
ip netns exec $netns iptables -t nat -I PREROUTING -d 10.96.0.10 -p udp -m comment --comment "default/dns: cluster IP" -m udp --dport 53 -m statistic --mode random --probability 1.0 -j DNAT --to-destination $podIP:53

# kubernetes service
ip netns exec $netns iptables -t nat -I PREROUTING -d 10.96.0.1 -p tcp -m comment --comment "default/dns: cluster IP" -m tcp --dport 443 -m statistic --mode random --probability 1.0 -j DNAT --to-destination 192.168.128.66:6443

# TODO: cluster role bindings for service account
kubectl create clusterrolebinding ${k8s_ns}-admin2 --serviceaccount=${k8s_ns}:default --clusterrole=cluster-admin --group=${k8s_ns}
```