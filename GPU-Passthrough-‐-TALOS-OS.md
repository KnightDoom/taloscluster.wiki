# GPU PASSTHROUGH STEPS


Reference: https://www.talos.dev/v1.9/talos-guides/configuration/nvidia-gpu-proprietary/


Reference: https://www.talos.dev/v1.9/talos-guides/configuration/nvidia-fabricmanager/

Note: Wiki was written on 12/21/2024 with drivers below on TALOS 1.9.0

My Extensions


```
192.168.86.26   runtime     ExtensionStatus   6             1         nonfree-kmod-nvidia-production        550.90.07-v1.8.4
192.168.86.26   runtime     ExtensionStatus   7             1         nvidia-container-toolkit-production   550.90.07-v1.16.1
```
NOTE: depending on your card you may need nvidia-fabricmanager
1. Utilize System extensions:
```
nvidia-container-toolkit-production
nonfree-kmod-nvidia-production

```

Verify:
```
talosctl get extensions

```


2. patch the nodes with gpu-worker-patch.yaml 
```
machine:

  kernel:

    modules:

      - name: nvidia

      - name: nvidia_uvm

      - name: nvidia_drm

      - name: nvidia_modeset

  sysctls:

    net.core.bpf_jit_harden: 1

```
```
talosctl patch mc --patch @gpu-worker-patch.yaml
```

3. confirm running:
```
talosctl read /proc/modules

```
Output should look like
```
nvidia_uvm 1146880 - - Live 0xffffffffc2733000 (PO)

nvidia_drm 69632 - - Live 0xffffffffc2721000 (PO)

nvidia_modeset 1142784 - - Live 0xffffffffc25ea000 (PO)

nvidia 39047168 - - Live 0xffffffffc00ac000 (PO)

```

4. create runtime class and apply it to cluster (part of template already)
```
---
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: nvidia
handler: nvidia
```
5. install plugin:
```
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin

helm repo update

helm install nvidia-device-plugin nvdp/nvidia-device-plugin --version=0.13.0 --set=runtimeClassName=nvidia

```
6. add node labels
```
       labels:
         gpu: "nvidia" # this one is personal, can be ignored.
         nvidia.com/gpu: "true"
         nvidia.com/gpu.present: "true"
```

7. Test it
```
kubectl run   nvidia-test   --restart=Never   -ti --rm   --image nvcr.io/nvidia/cuda:12.1.0-base-ubuntu22.04   --overrides '{"spec": {"runtimeClassName": "nvidia"}}'   nvidia-smi
```
NOTE: i am using 12.1.0... 12.5.0 did not work for my driver version due to old cuda drivers in TALOS.



# Side note:
## Plex:


make sure pod spec has 

`runtimeClassName: nvidia`


and env variables:

`env:`


` NVIDIA_VISIBLE_DEVICES: all`


 `NVIDIA_DRIVER_CAPABILITIES: compute,video,utility`


