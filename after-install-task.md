# Konfigurasi Cloud Pak for Data

setelah proses instalasi, kita perlu mengkonfigurasi cloud pak for data agar dapat dipakai oleh pengguna,
namun sebelum melakukan konfigurasi, mari kita lihat kondisi platform kita terlebih dahulu. kita dapat melihatnya di menu monitoring

![High Overview monitoring](images/after-monitoring-1.png)
![High Overview monitoring](images/after-monitoring-2.png)
![High Overview monitoring](images/after-monitoring-3.png)
![High Overview monitoring](images/after-monitoring-4.png)
![High Overview monitoring](images/after-monitoring-5.png)
![High Overview monitoring](images/after-monitoring-6.png)
![High Overview monitoring](images/after-monitoring-7.png)
![High Overview monitoring](images/after-monitoring-8.png)
![High Overview monitoring](images/after-monitoring-9.png)
![High Overview monitoring](images/after-monitoring-10.png)



konfigurasi tersebut meliputi : 



## 1. Disabling SELinux Relabeling (WARNING !!!)
SELinux relabeling membuat lama operasi tulis yang besar ke storage. SELinux relabeling pada storage volume yang menggunakan CSI driver dengan banyak folder dapat menunda pod memasuki status Running. 
Karena penundaan ini, SELinux relabeling dapat menyebabkan CreateContainerError ketika relabeling file dan folder dalam storage volume tidak dapat diselesaikan tepat waktu. issue ini membuat kita tidak dapat menjalankan bulk operation.
### 1.1. Buat MachineConfig resource
jalankan perintah dibawah
```bash
cat << EOF | oc apply -f -
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-worker-selinux-configuration
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,W2NyaW8ucnVudGltZS5ydW50aW1lcy5zZWxpbnV4XQpydW50aW1lX3BhdGggPSAiL3Vzci9iaW4vcnVuYyIKcnVudGltZV9yb290ID0gIi9ydW4vcnVuYyIKcnVudGltZV90eXBlID0gIm9jaSIKYWxsb3dlZF9hbm5vdGF0aW9ucyA9IFsiaW8ua3ViZXJuZXRlcy5jcmktby5UcnlTa2lwVm9sdW1lU0VMaW51eExhYmVsIl0K
        mode: 0640
        overwrite: true
        path: /etc/crio/crio.conf.d/01-selinux.conf
  osImageURL: ""
EOF
```
### 1.2. Buat RuntimeClass resource
jalankan perintah dibawah
```bash
cat << EOF | oc apply -f -
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: selinux
handler: selinux
EOF
```
### 1.3. Tunggu status Ready

jalankan perintah berikut
```bash
oc get mcp
```
tunggu sampai proses update selesai dengan melihat semua status machineconfig pada kolom Updating menjadi **True**.
proses ini tergantung dari banyaknya service yang terinstall. dikarenakan semua pods terkait dengan service akan direstart

### 1.4. enable SELinux for Common Core service 
jalankan perintah berikut
```bash
oc patch ccs ccs-cr --namespace=${PROJECT_CPD_INST_OPERANDS} --type=merge --patch='{"spec":{"selinux_enabled": true}}'
```
### 1.5. enable SELinux for Datastage service
jalankan perintah berikut
```bash
oc patch datastage datastage --namespace=${PROJECT_CPD_INST_OPERANDS} --type=merge --patch='{"spec":{"selinux_enabled": true}}'
```

### 1.5. enable SELinux for IBM Knowledge Catalog service
jalankan perintah berikut
```bash
mkdir -p /mnt/cpd/cpd-cli-workspace/olm-utils-workspace/work/rsi
cd /mnt/cpd/cpd-cli-workspace/olm-utils-workspace/work/rsi
```

buat file dengan nama **annotation-spec.json** dan berikut kontennya
```bash
[{"op":"add","path":"/metadata/annotations/io.kubernetes.cri-o.TrySkipVolumeSELinuxLabel","value":"true"}]
```

buat file dengan nama **specpatch.json** dan berikut kontennya
```bash
[{"op":"add","path":"/spec/runtimeClassName","value":"selinux"}]
```

lalu, jalankan perintah berikut
```bash
cpd-cli manage create-rsi-patch --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --patch_type=rsi_pod_annotation --patch_name=prof-pg-migration-annotation-selinux --description="This annotation patch is for selinux relabeling disabling on CSI based storages for for wdp profiling postgres migration pods" --include_labels=job-name:wdp-profiling-postgres-migration --state=active--spec_format=json --patch_spec=/tmp/work/rsi/annotation-spec.json
```

```bash
cpd-cli manage create-rsi-patch --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --patch_type=rsi_pod_spec --patch_name=prof-pg-migration-runtimes-pod-spec-selinux --description="This spec patch is for selinux relabeling disabling on CSI based storages for for wdp profiling postgres migration pods" --include_labels=job-name:wdp-profiling-postgres-migration --state=active --spec_format=json --patch_spec=/tmp/work/rsi/specpatch.json
```

## 2. Integrasi Ke IDP
setelah prose relabelling, kita integrasikan cloud pak for data dengan IDP, disini saya mengintegrasikan dengan Active Directory
kita dapat menambahkan beberapa pengguna untuk dijadikan administrator dan role role yang lain.
kedepannya hindari menggunakan user cpadmin untuk mengelola platform ini

### 2.1. Buka menu identity provider
![menu](images/iam-1.png)

### 2.2. Tambahkan identity provider dengan klik tombol add connection > LDAP 
![iam-2](images/iam-2.png)

### 2.3. Lengkapi inforamasi yang dibutuhkan, untuk server type pilih microsoft active directory
![iam-3](images/iam-3.png)

### 2.4. Hasil
![iam-4](images/iam-4.png)

### 2.5. Buka menu access control
![iam-5](images/iam-1.png)

### 2.6. Tambahkan user melalui menu access control dengan menekan tombol add users
![iam-5](images/iam-5.png)

### 2.7. Masukkan user ID dari Active Directory yang ingin ditambahkan
![iam-6](images/iam-6.png)
![iam-7](images/iam-7.png)

### 2.8. Jika sudah selesai, klik tombol next
![iam-8](images/iam-8.png)

### 2.8. Assign role langsung ke user
![iam-9](images/iam-9.png)

### 2.9. Assign sebagai administrator, kedepannya hindari menggunakan akun cpadmin
![iam-10](images/iam-10.png)

### 2.10. Summary 
![iam-11](images/iam-11.png)

### 2.11. Hasil
![iam-11](images/iam-12.png)

### 2.12. Sekarang kita dapat login menggunakan AD
![smtp-1](images/smtp-0.png)

![smtp-2](images/smtp-01.png)

## 3. Integrasi Ke SMTP Server
setelah menambahkan user, kita dapat mengintegrasikan platform ke SMTP, yang nantinya tujuannya adalah untuk memberikan notifikasi ke pengguna terkait dengan events yang sedang terjadi pada platform
### 3.1. Buka menu Configuration and Setting, dan pilih email notification
![smtp-2](images/smtp-1.png)
### 3.2. Lengkapi informasi yang dibutuhkan
![smtp-3](images/smtp-2.png)
### 3.3. Buka menu Configuration and Setting, lalu pilih  alert forwarding, lalu klik tombol add recipients, tambahkan user yang ingin dikirimi notifikasi.
![smtp-3](images/smtp-3.png)
### 3.4. Recipient akan menerima dummy email
![smtp-5](images/smtp-5.png)

## 4. Integrasi Ke Data Storage
kita dapat mengintegrasikan platform ke storage volume untuk dapat mengelola resource yang tersimpan didalam storage tersebut untuk dapat digunakan didalam platform

### 4.1. Klik menu storage volume, lalu klik tombol add volume
![smb-1](images/smb-1.png)

### 4.2. Lengkapi data storage volume yang diperlukan
![smb-2](images/smb-2.png)

### 4.3. Tunggu status dan file server status menjadi running
![smb-3](images/smb-3.png)

### 4.4. Periksa tab file browser untuk memverifikasi folder dan file dalam volume
![smb-4](images/smb-4.png)

### 4.4. Periksa tab access control, kita dapat menambahkan user lain untuk mengakses volume
![smb-5](images/smb-5.png)

## 5. Manual Scaling Service
| Syntax                                                              | Description |
|---------------------------------------------------------------------| ----------- |
| Level 1 Minimal CPU reservation                                     | When you use this setting, pods are configured so that minimal CPU resources are reserved on the cluster. However, growth is constrained to a configured maximum. This setting is appropriate for environments with low concurrency where you want to free up CPU resources when the service is inactive for long periods of time. This setting does not guarantee resiliency through redundant pod replicas.|
| Level 2 Small workloads Resiliency not guaranteed                   | When you use this setting, pods are configured with the minimum recommended footprint. Some pods grow to consume more CPU resources when they are active. However, growth is constrained to a configured maximum. This setting is appropriate for environments with low concurrency. This setting does not guarantee resiliency through redundant pod replicas.|
| Level 3 Resiliency and concurrency                                  | When you use this setting, the service can handle moderate workloads with a reasonable level of redundancy for resilience.|
| Level 4 High availability with large workloads                      | When you use this setting, the service can handle larger workloads and more users with better resiliency. With this setting, the service is more likely to remain available when failures or disruptions occur.|
| Level 5 High availability with large workloads and more concurrency | When you use this setting, the service can handle substantial workloads and many concurrent users with resiliency and redundancy. With this setting, the service is more likely to remain available when failures or disruptions occur.|

### 5.1. Lihat konfigurasi scaling service saat ini
jalankan perintah dibawah
```bash
cpd-cli manage get-scale-config --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --components=ccs,cpfs,analyticsengine,datalineage,dv,datastage_ent,wkc
```

### 5.2. Scale Service
contoh dibawah ini adalah untuk manual scale datastage
```bash
export SCALE=[level_1 | level_2 | level_3 | level_4 | level_5]
cpd-cli manage apply-scale-config --cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} --components=datastage_ent --scale=${SCALE}
```
