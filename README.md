# Instalasi Cloud Pak for Data 5.2.2

Langkah langkah berikut ini, untuk menginstall service service berikut
1. IBM Knowledge Catalog
2. IBM Manta Datalineage
3. IBM Datastage Enterprise
4. IBM Data Virtualization


# 1. Setup VM Workstation
## Prasyarat

- Sebuah virtual machine (spesifikasi minimum 4 vCPU, 8 GB Memory, 300GB Storage)
- Sistem operasi yang digunakan adalah RHEL 8 atau RHEL 9
- Virtual machine dapat mengakses github.com dan icr.io
- Virtual machine dapat mengakses alamat openshift cluster

## Prosedur
### 1.1. install packages

jalankan perintah dibawah
```bash
sudo dnf install nano wget zip
``` 
### 1.2. install docker
jalankan perintah dibawah

```bash
sudo dnf remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate  docker-engine podman runc
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo systemctl start docker
```

### Tips : verifikasi status docker
```bash
systemctl status docker
```
**expected output :** [Docker Status](logs/docker-status.log)

### 1.3. Install cpd-cli
jalankan perintah dibawah

```bash
mkdir -p /mnt/cpd && cd /mnt/cpd
wget https://github.com/IBM/cpd-cli/releases/download/v14.2.2/cpd-cli-linux-EE-14.2.2.tgz
tar -xvf cpd-cli-linux-EE-14.2.2.tgz
export PATH=/mnt/cpd/cpd-cli-linux-EE-14.2.2-2727:$PATH
export CPD_CLI_MANAGE_WORKSPACE=/mnt/cpd
```

### 1.4. Pull image dan jalankan OLM Utils Container
jalankan perintah dibawah

```bash
cpd-cli manage restart-container
```

**expected output :** [OLM Utils Container](logs/olm-utils-container.log)


**Tips : Verifikasi container cpd-cli telah berjalan**
```bash
docker container ls
```

**expected output :**
```bash
CONTAINER ID   IMAGE                                   COMMAND                  CREATED         STATUS         PORTS     NAMES
f7843139f795   icr.io/cpopen/cpd/olm-utils-v3:latest   "/usr/local/bin/entr…"   5 minutes ago   Up 5 minutes             olm-utils-play-v3
```


### 1.5. Install openshift client (oc)
jalankan perintah dibawah


```bash
wget https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/4.19.15/openshift-client-linux-amd64-rhel9-4.19.15.tar.gz
```
jalankan perintah dibawah

```bash
tar -xvf openshift-client-linux-amd64-rhel8-4.19.15.tar.gz
chmod +x oc kubectl /usr/bin
mv oc kubectl /usr/bin
rm README.md
```

**Untuk Testing**
```bash
oc version
```

**expected output :**
```bash
Client Version: 4.19.15
Kustomize Version: v5.5.0
```

# 2. Mengumpulkan Informasi Openshift Cluster

## Prasyarat
- VM harus bisa terhubung dengan openshift cluster
## Prosedur
### 2.1. Buat file environment variable
```bash
touch cpd_env.sh && chmod +x cpd_env.sh
nano cpd_env.sh
```
### 2.2. Isi file tersebut dengan informasi yang dibutuhkan
contoh isi file dapat dilihat [disini](configuration/cpd_env.sh), ganti YOUR_VALUE dengan nilai yang sesuai

### 2.3. Execute file
jalankan perintah dibawah

```bash
source cpd_env.sh
```

**Tips : cek environment variable yang sudah di set**
```bash
env
```

# 3. Menyiapkan Openshift Cluster

## 3.1. Login ke OCP
jalankan perintah dibawah

```bash
${CPDM_OC_LOGIN}
```

**expected output :** [cpdm oc login logs](logs/cpdm-oc-login.log)

## 3.2. Tambahkan Pull Secret Ke OCP
jalankan perintah dibawah

```bash
cpd-cli manage add-icr-cred-to-global-pull-secret --entitled_registry_key=${IBM_ENTITLEMENT_KEY}
```

**expected output :** [add global pull secret](logs/add-global-pull-secret.log)

## 3.3. Periksa Daftar Node
jalankan perintah dibawah

```bash
cpd-cli manage oc get nodes
```

**expected output :**
```bash
[INFO] 2025-11-22T02:39:57.866274Z Checking architecture: amd64
[INFO] 2025-11-22T02:39:57.866328Z Checking podman or docker
[INFO] 2025-11-22T02:39:57.909519Z Dockerexe: docker
[INFO] 2025-11-22T02:39:57.909659Z User-specified workspace: /mnt/cpd
[INFO] 2025-11-22T02:39:57.974292Z Container olm-utils-play-v3 is running already. Image: icr.io/cpopen/cpd/olm-utils-v3:latest
[INFO] 2025-11-22T02:39:58.009298Z Processing subcommand oc
[INFO] 2025-11-22T02:39:58.009396Z Run command: docker exec -it olm-utils-play-v3 oc get nodes
NAME        STATUS   ROLES                  AGE    VERSION
master-1    Ready    control-plane,master   123m   v1.29.14+f3cb5c1
master-2    Ready    control-plane,master   123m   v1.29.14+f3cb5c1
master-3    Ready    control-plane,master   123m   v1.29.14+f3cb5c1
storage-1   Ready    worker                 99m    v1.29.14+f3cb5c1
storage-2   Ready    worker                 99m    v1.29.14+f3cb5c1
storage-3   Ready    worker                 99m    v1.29.14+f3cb5c1
worker-1    Ready    worker                 99m    v1.29.14+f3cb5c1
worker-2    Ready    worker                 99m    v1.29.14+f3cb5c1
worker-3    Ready    worker                 99m    v1.29.14+f3cb5c1
worker-4    Ready    worker                 99m    v1.29.14+f3cb5c1
[SUCCESS] 2025-11-22T02:40:00.137828Z You may find output and logs in the /mnt/cpd/cpd-cli-workspace/olm-utils-workspace/work directory.
[SUCCESS] 2025-11-22T02:40:00.143076Z The oc command ran successfully.
```

**Tips : tunggu sampai status semua worker node ready**


## 3.4. Install Shared Cluster Component
jalankan perintah dibawah

```bash
cpd-cli manage apply-cluster-components --release=${VERSION} --license_acceptance=true --licensing_ns=${PROJECT_LICENSE_SERVICE}
```

**expected output :** [install shared cluster component](logs/install-shared-cluster-component.log)

## 3.5. Buat Cluster Role Binding (apabila ingin install scheduling service dan OCP yang digunakan diatas versi 4.18.16)
jalankan perintah dibawah

```bash
oc create clusterrolebinding ibm-cpd-scheduling-system-kube-scheduler --clusterrole=system:kube-scheduler --serviceaccount=${PROJECT_SCHEDULING_SERVICE}:ibm-cpd-scheduling-operator
oc create clusterrolebinding ibm-cpd-scheduling-system-volume-scheduler --clusterrole=system:volume-scheduler --serviceaccount=${PROJECT_SCHEDULING_SERVICE}:ibm-cpd-scheduling-operator
```

## 3.6. Install Scheduling Service
jalankan perintah dibawah

```bash
cpd-cli manage apply-scheduler --release=${VERSION} --license_acceptance=true --scheduler_ns=${PROJECT_SCHEDULING_SERVICE}
```

**Expected output :** [install scheduling service](logs/install-scheduler-service.log)

## 3.6. Tuning Infrastructure

### 3.6.1. Tuning HAProxy
jalankan perintah dibawah di VM load balancer

```bash
export TIMEOUT_SETTING=5m
sed -i -e "/timeout client/s/ [0-9].*/ ${TIMEOUT_SETTING}/" /etc/haproxy/haproxy.cfg
sed -i -e "/timeout server/s/ [0-9].*/ ${TIMEOUT_SETTING}/" /etc/haproxy/haproxy.cfg
sudo systemctl restart haproxy
```
### 3.6.2. Tuning Process ID Limit

jalankan perintah dibawah
```bash
${OC_LOGIN}
oc get kubeletconfig
```

jika hasilnya no resource found, jalankan perintah dibawah

```bash
oc apply -f - << EOF apiVersion: machineconfiguration.openshift.io/v1 kind: KubeletConfig metadata: name: cpd-kubeletconfig spec: kubeletConfig: podPidsLimit: 16384 machineConfigPoolSelector: matchExpressions: - key: pools.operator.machineconfiguration.openshift.io/worker operator: Exists EOF
```

jika hasilnya terdapat nama kubeletconfig, maka jalankan perintah dibawah
```bash
oc patch kubeletconfig NAMA_KUBELETCONFIG --type=merge --patch='{"spec":{"kubeletConfig":{"podPidsLimit":16384}}}'
```

# 4. Mempersiapkan Openshift Cluster
## 4.1. Health Check
###  4.1.1. Health Check Cluster

jalankan perintah dibawah

```bash
cpd-cli health cluster
```

**expected output :** [health check cluster](logs/health-check-cluster.log)

###  4.1.2. Health Check Nodes
jalankan perintah dibawah

```bash
cpd-cli health nodes
```

**expected output :** [health check node](logs/health-check-nodes.log)


###  4.1.3. Health Network Performance
jalankan perintah dibawah

```bash
cpd-cli health network-performance
```

**expected output :** [health check network](logs/health-check-network.log)


## 4.2. Buat Openshift Project
jalankan perintah dibawah

```bash
oc new-project ${PROJECT_CPD_INST_OPERATORS}
oc new-project ${PROJECT_CPD_INST_OPERANDS}
```

## 4.3. Apply Permission
jalankan perintah dibawah

```bash
cpd-cli manage authorize-instance-topology --cpd_operator_ns=${PROJECT_CPD_INST_OPERATORS} --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```

**expected output :** [project permission](logs/project-permission.log)


# 5. Install IBM Software Hub Instance

## 5.1. Apply License
jalankan perintah dibawah

```bash
cpd-cli manage get-license --release=${VERSION} --license-type=EE
```

**expected output :** [apply license](logs/get-license.log)


## 5.2. Install Instance
jalankan perintah dibawah

```bash
cpd-cli manage setup-instance --release=${VERSION} --license_acceptance=true --cpd_operator_ns=${PROJECT_CPD_INST_OPERATORS} --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --block_storage_class=${STG_CLASS_BLOCK} --file_storage_class=${STG_CLASS_FILE} --run_storage_tests=true
```

**expected output :** [install software hub instance](logs/install-software-hub-instance.log)

## 5.3. Periksa Operands
jalankan perintah dibawah

```bash
cpd-cli manage get-cr-status --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```

**expected output :** [check software hub instance status](logs/check-sh-status.log)

## 5.4. Periksa Operator dan Operands Resource
jalankan perintah dibawah

```bash 
cpd-cli health operators --operator_ns=${PROJECT_CPD_INST_OPERATORS} --control_plane_ns=${PROJECT_CPD_INST_OPERANDS}
```
**expected output :** [health check service operator](logs/health-check-service-operator.log)

```bash 
cpd-cli health operands --control_plane_ns=${PROJECT_CPD_INST_OPERANDS}
```
**expected output :** [health check service operands](logs/health-check-service-operands.log)

## 5.5. Lihat URL Login dan Credential IBM Software
jalankan perintah dibawah

```bash
cpd-cli manage get-cpd-instance-details --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --get_admin_initial_credentials=true
```
**expected output :** [check software hub credentials](logs/software-hub.credential.log)

# 6. Setup IBM Software Hub
## 6.1. Install Priviledge Monitoring
jalankan perintah dibawah

```bash
oc new-project ${PROJECT_PRIVILEGED_MONITORING_SERVICE}
cpd-cli manage apply-privileged-monitoring-service --privileged_service_ns=${PROJECT_PRIVILEGED_MONITORING_SERVICE} --cluster_components_ns=${PROJECT_SCHEDULING_SERVICE} --cpd_operator_ns=${PROJECT_CPD_INST_OPERATORS} --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```
**expected output :** [install privilige monitoring](logs/install-cpd-monitoring.log)

## 6.2. Install Admission Control Webhook
jalankan perintah dibawah

```bash
cpd-cli manage install-cpd-config-ac --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```
**expected output :** [install admission control](logs/install-admission-controller.log)
```bash
cpd-cli manage enable-cpd-config-ac --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```
**expected output :** [enable admission control](logs/enable-admission-controller.log)

## 6.3. Apply License
jalankan perintah dibawah

```bash
cpd-cli manage apply-entitlement --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --entitlement=cpd-enterprise
```
**expected output :** [apply cpd license](logs/apply-license.log)


lanjutkan dengan apply license produk lain
```bash
cpd-cli manage apply-entitlement --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --entitlement=data-lineage
cpd-cli manage apply-entitlement --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --entitlement=datastage
```

# 7. Install Produk
## 7.1. Enable Product Options
jalankan perintah dibawah

```bash
cd /mnt/cpd/cpd-cli-workspace/olm-utils-workspace/work
touch install-options.yaml
nano install-options.yaml
```
isi file tersebut dengan konten berikut

## 7.2. Set DB2U Privilege
```bash
oc apply -f - <<EOF
apiVersion: v1
data:
  DB2U_RUN_WITH_LIMITED_PRIVS: "false"
kind: ConfigMap
metadata:
  name: db2u-product-cm
  namespace: ${PROJECT_CPD_INST_OPERATORS}
EOF
```

## 7.3. Install Produk
```bash
cpd-cli manage apply-olm --release=${VERSION} --cpd_operator_ns=${PROJECT_CPD_INST_OPERATORS} --components=${COMPONENTS}
```
**expected output :** [install service operator](logs/install-service-operators.log)

```bash
cpd-cli manage apply-cr --release=${VERSION} --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --components=${COMPONENTS} --block_storage_class=${STG_CLASS_BLOCK} --file_storage_class=${STG_CLASS_FILE} --license_acceptance=true --param-file=/tmp/work/install-options.yml
```
**expected output :** [install service operands](logs/install-service-operands.log)

## Next Step

setelah proses instalasi, kita dapat melanjutkan ke proses [konfigurasi](after-install-task.md)