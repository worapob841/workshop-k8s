# k8s-hami-gpu-yaml

ไฟล์ YAML ที่ใช้ในชุด workshop "K8s + HAMi GPU for AI Workload" แยกตาม Session และบท ชื่อไฟล์ตรงกับที่เรียกในสไลด์ (`kubectl apply -f <ไฟล์>`)

| โฟลเดอร์ | เนื้อหา |
|---|---|
| `session1-kubernetes/` | ตัวอย่างประกอบบท Pod, Deployment, Service, Namespace |
| `lab/` | โจทย์ท้าย Session 1 (แอปโน้ต) แยกไว้ต่างหาก เฉลยอยู่ใน `lab/solution/` |
| `session2-gpu/` | GPU pod: ทดสอบ GPU, sharing, HAMi, พิสูจน์ limit |

## session1-kubernetes

| ไฟล์ | บท |
|---|---|
| `pod/pod-demo.yaml` | Pod |
| `deployment/deploy-demo.yaml` | Deployment |
| `service/svc-demo.yaml`, `svc-nodeport.yaml` | Service |
| `namespace/ns-demo.yaml` | Namespace |

## lab (โจทย์)

`lab/solution/` คือเฉลย: `api-deploy.yaml`, `api-svc.yaml`, `web-deploy.yaml`, `web-svc.yaml`, `api-pvc.yaml` ใช้ image `worapob/lab-notes-*` บน Docker Hub ถ้าจะแจกโจทย์ให้ผู้เรียน ไม่ต้องแจกโฟลเดอร์ `solution/`

## session2-gpu

| ไฟล์ | บท | หมายเหตุ |
|---|---|---|
| `gpu-node-prep/cuda-test.yaml` | เตรียม GPU node | ทดสอบก่อนติดตั้ง HAMi (device plugin ของ GPU Operator) |
| `gpu-sharing/gpu-a.yaml`, `gpu-b.yaml` | GPU sharing | pod สองตัวขอ GPU ทั้งตัว ตัวที่สองจะ `Pending` |
| `hami-gpu-pod/gpu-a.yaml`, `gpu-b.yaml` | HAMi GPU pod | `gpumem` 2048 / 4096 |
| `verify-limits/torch-a.yaml`, `torch-b.yaml` | พิสูจน์ limit | pod เปล่า แล้ว `kubectl exec` เข้าไปรัน python |
| `verify-limits/bench-30.yaml`, `bench-100.yaml` | พิสูจน์ limit | `gpucores` 30 / 100 ลบตัวหนึ่งก่อนสร้างอีกตัว |

ไฟล์ใน `hami-gpu-pod/` และ `verify-limits/` ใช้ `runtimeClassName: nvidia-legacy` ซึ่งทดสอบกับ MicroK8s 1.35.6 + GPU Operator + HAMi 2.9.0 เท่านั้น ใช้ namespace `demo` (`kubectl create namespace demo`)
`torch-b.yaml` และ `bench-100.yaml` ไม่ได้อยู่ในสไลด์ทั้งไฟล์ สร้างจากไฟล์คู่กันตามที่สไลด์บอก (เปลี่ยน `name` และ `gpumem` / `gpucores`)
