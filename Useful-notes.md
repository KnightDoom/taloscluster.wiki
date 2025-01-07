machineDisks:
  - device: /dev/sdb
    partitions:
      - mountpoint: /var/mnt/longhorn

^ for asking for a different disk?

Longhorn automatic restore ? how

Temporarily run a psql client
```
kubectl run psql-client --rm -it --image=postgres:16 --restart=Never -- bash
```
Get and decrypt a Db password
```
 kubectl -n database get secret postgres-pguser-postgres -o json | jq -r '.data | to_entries[] | .key + ": " + (.value | @base64d)'
```

Run a busybox with curl
```
kubectl run busybox-curl --image=byrnedo/alpine-curl --restart=Never --command -- sleep 3600
```

