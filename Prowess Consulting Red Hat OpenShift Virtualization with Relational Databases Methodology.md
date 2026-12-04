# Methodology for Red Hat® OpenShift® Platform–Based Comparisons

**Table 1. Servers under test (SUTs)**

| Component | Intel Generic Server | Supermicro® SYS-222H-TN | HPE® ProLiant® Compute DL380 Gen12 |
|---|---|---|---|
| Node count | 4 | 4 | 4 |
| CPU | 2 x Intel® Xeon® Silver 4314 | 2 x Intel Xeon 6737P | 2 x Intel Xeon 6737P |
| Memory | 512 GB | 1 TB | 1 TB |
| Disk | 2 x 480 GB Intel® solid-state drive (SSD)<br>2 x 2 TB Intel SSD | 1 x 1.5 GB Micron® SSD<br>1 x 1.8 GB KIOXIA® SSD<br>1 x 900 GB Micron SSD | 2 x 960 GB HPE® SSD<br>4 x 1.6 TB HPE SSD |
| Operating System (OS) | Red Hat® Enterprise Linux® CoreOS® 9.6.20251219-0 (Plow) | Red Hat Enterprise Linux CoreOS 9.6.20260204-0 (Plow) | Red Hat Enterprise Linux CoreOS 9.6.20260217-1 (Plow) |

## Cluster Configuration

This section outlines the steps taken by Prowess Consulting’s engineers to set up and [configure the Red Hat OpenShift clusters](#red-hat-openshift-cluster-configuration).

### Cluster Creation

1. Log in to the Red Hat Hybrid Cloud Console web user interface (UI):

   a. To create a new cluster record, click **Create cluster** \> **Datacenter** \> **Assisted Installer**.

   b. To identify the cluster, fill in the **Cluster Name** and **Base Domain**, then click **Next**

   c. To deploy a single-node control plane, select **SNO (Single Node OpenShift)** as the cluster type.

   d. To keep operator defaults, leave the **Operators** page as-is, and then click **Next**.

   e. To enter host discovery, on the **Host Discovery** page, click **Add hosts**.

   f. To allow Secure Shell (SSH) access, paste your SSH public key into the **SSH public key** field.

   g. To generate the discovery ISO, click **Generate Discovery ISO**, and then record the signed URL.

2. To get the install ISO onto the jump host, open an SSH terminal to the jump host and run the following:

   ```bash
   wget -O discovery_image_<cluster>.iso '<ISO_URL_FROM_STEP_1g>'
   ```

3. To boot to the downloaded ISO image, log in to the control plane node’s baseboard management controller (BMC) interface, mount the **discovery\_image\_\<cluster\>.iso** ISO, and then boot the system to that image.

4. To continue the discovery process, return to the Red Hat Hybrid Cloud Console web UI and wait for the host to appear.

   a. To accept defaults, click **Next** on the **Storage** page.

   b. To accept defaults, click **Next** on the **Network** page.

   c. To kick off the installation, review cluster details and then click **Install Cluster**.

   d. Record the **kubeadmin** password and download the **kubeconfig** from the **Install complete** screen.

5. Upload the **kubeconfig** file downloaded previously to the jump host.

6. Return to the SSH session to the jump host, and then edit the kubeconfig file, updating the server value to the server: **https://*****\<ControlPlaneIP\>*****:6443**

7. To enable access from the local system to the cluster’s web interface, open the hosts file and add the following, where base-domain is what was entered in step 1b:

   ```text
   <ControlPlaneIP> console-openshift-console.apps.<base-domain>
   <ControlPlaneIP> oauth-openshift.apps.<base-domain>
   ```

   a. If needed, configure a Socket Secure (SOCKS) proxy via the jump host and direct your local browser to use the SOCKS proxy.

8. To add worker nodes to the cluster, from the jump host SSH terminal, set the **KUBECONFIG** environment variable:

   ```bash
   export KUBECONFIG=<KUBECONFIG_PATH>
   ```

   a. To extract the worker ignition config, run the following:

      ```bash
      ./oc extract -n openshift-machine-api secret/worker-user-data-managed --keys=userData --to=- --insecure-skip-tls-verify > worker.ign
      ```

   b. To get the Red Hat Enterprise Linux CoreOS live ISO URL, run the following:

      ```bash
      ./oc get configmap/coreos-bootimages -n openshift-machine-config-operator -o jsonpath='{.data.stream}' --insecure-skip-tls-verify  | jq -r '.architectures.x86_64.artifacts.metal.formats.iso.disk.location'
      ```

   c. To download the live ISO, run the following (substituting the URL from the prior step):

      ```bash
      curl <URL_FROM_STEP_8b> --output rhcos-live.iso
      ```

   d. To host the ignition file from the control plane, copy it and start a web server:

      ```bash
      scp -i ~/.ssh/250123 worker.ign core@<ControlPlaneIP>:/home/core/
      ssh -i ~/.ssh/250123 core@<ControlPlaneIP> 'cd /home/core && python3 -m http.server 8080'
      ```

9. To boot each worker to the live ISO, use the worker nodes’ BMC to mount and boot from **rhcos-live.iso**.

10. Once booted, open the BMC virtual console to access the instance.

11. To identify the available disks and select the installation volume, run the following:

    ```bash
    fdisk -l
    ```

12. To begin the installation process, specifying the previously identified disk ID, run the following:

    ```bash
    sudo coreos-installer install /dev/$DiskID \
      --ignition-url=http://<ControlPlaneIP>:8080/worker.ign \
      --insecure-ignition \
      --append-karg ip=<WORKER_IP>::10.7.10.1:255.255.255.0:<WORKER_HOSTNAME>:ens5f1:none \
      --append-karg nameserver=<ControlPlaneIP> \
      --append-karg nameserver=8.8.8.8
    sudo reboot
    ```

13. From the jump host SSH session, to approve the first wave of pending certificate signing requests (CSR), run the following:

    ```bash
    ./oc get csr -o name --insecure-skip-tls-verify | xargs ./oc adm certificate approve --insecure-skip-tls-verify
    ```

14. To watch for the second wave of CSRs, run the following:

    ```bash
    watch "./oc get csr --insecure-skip-tls-verify"
    ```

15. To approve the second wave of CSRs, run the following:

    ```bash
    ./oc get csr -o name --insecure-skip-tls-verify | xargs ./oc adm certificate approve --insecure-skip-tls-verify
    ```

16. Repeat from step 9 for each worker node.

17. To prevent the control plane from scheduling user workloads, run the following:

    ```bash
    ./oc patch scheduler cluster --type=merge  -p '{"spec":{"mastersSchedulable":false}}'  --insecure-skip-tls-verify
    ```

18. To create operator name spaces, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: v1
    kind: Namespace
    metadata:
      name: openshift-local-storage
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
      name: openshift-nmstate
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
      name: openshift-storage
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
      name: openshift-cnv
    EOF
    ```

19. To create the operators, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: operators.coreos.com/v1
    kind: OperatorGroup
    metadata:
      name: openshift-local-storage
      namespace: openshift-local-storage
    spec:
      targetNamespaces:
      - openshift-local-storage
    ---
    apiVersion: operators.coreos.com/v1
    kind: OperatorGroup
    metadata:
      name: openshift-nmstate
      namespace: openshift-nmstate
    spec:
      targetNamespaces:
      - openshift-nmstate
    ---
    apiVersion: operators.coreos.com/v1
    kind: OperatorGroup
    metadata:
      name: openshift-storage
      namespace: openshift-storage
    spec:
      targetNamespaces:
      - openshift-storage
    ---
    apiVersion: operators.coreos.com/v1
    kind: OperatorGroup
    metadata:
      name: openshift-cnv
      namespace: openshift-cnv
    spec:
      targetNamespaces:
      - openshift-cnv
    EOF
    ```

20. To subscribe to the operators, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: operators.coreos.com/v1alpha1
    kind: Subscription
    metadata:
      name: local-storage-operator
      namespace: openshift-local-storage
    spec:
      channel: stable
      name: local-storage-operator
      source: redhat-operators
      sourceNamespace: openshift-marketplace
    ---
    apiVersion: operators.coreos.com/v1alpha1
    kind: Subscription
    metadata:
      name: kubernetes-nmstate-operator
      namespace: openshift-nmstate
    spec:
      channel: stable
      name: kubernetes-nmstate-operator
      source: redhat-operators
      sourceNamespace: openshift-marketplace
    ---
    apiVersion: operators.coreos.com/v1alpha1
    kind: Subscription
    metadata:
      name: odf-operator
      namespace: openshift-storage
    spec:
      channel: stable-4.20
      name: odf-operator
      source: redhat-operators
      sourceNamespace: openshift-marketplace
    ---
    apiVersion: operators.coreos.com/v1alpha1
    kind: Subscription
    metadata:
      name: kubevirt-hyperconverged
      namespace: openshift-cnv
    spec:
      channel: stable
      name: kubevirt-hyperconverged
      source: redhat-operators
      sourceNamespace: openshift-marketplace
    EOF
    ```

21. To confirm that all operators reach the Succeeded phase before proceeding, run the following:

    ```bash
    ./oc get csv -A --insecure-skip-tls-verify  | grep -E '(local|nmstate|odf|cnv|kubevirt|ocs|hco)'
    ```

22. To create the **NMstate**, which will be used for dedicated storage traffic, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: nmstate.io/v1
    kind: NMState
    metadata:
      name: nmstate
    EOF
    ```

23. To apply ODF storage labels to the worker nodes, run the following, specifying the correct node names for the cluster in place of ***ocp-w-#***:

    ```bash
    for node in ocp-w-1 ocp-w-2 ocp-w-3 ocp-w-4; do
      ./oc label node $node cluster.ocs.openshift.io/openshift-storage='' \
        --insecure-skip-tls-verify
    done
    ```

24. To apply Rook rack topology labels, run the following:

    ```bash
    ./oc label node ocp-w-1 topology.rook.io/rack=rack0 --insecure-skip-tls-verify
    ./oc label node ocp-w-2 topology.rook.io/rack=rack1 --insecure-skip-tls-verify
    ./oc label node ocp-w-3 topology.rook.io/rack=rack2 --insecure-skip-tls-verify
    ./oc label node ocp-w-4 topology.rook.io/rack=rack0 --insecure-skip-tls-verify
    ```

25. To label the workload node, run the following:

    ```bash
    ./oc label node ocp-w-2 vm-workload=user-vms --insecure-skip-tls-verify
    ```

26. To taint the VM workload node so only VM pods land there, run the following:

    ```bash
    ./oc adm taint nodes ocp-w-2 vm-workload=user-vms:NoSchedule --insecure-skip-tls-verify
    ```

27. To identify which network interface controller (NIC) on each worker is the primary (public) interface and which is free to use for storage, run the following:

    ```bash
    ./oc debug node/<WORKER> --insecure-skip-tls-verify -- chroot /host ip -br -c addr
    ```

28. To apply the per-worker NMstate, assuming a NIC of **ens5f0**, and an available Classless Inter-Domain Routing (CIDR) address of **192.168.100.0/24**, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: nmstate.io/v1
    kind: NodeNetworkConfigurationPolicy
    metadata:
      name: storage-network-w1
    spec:
      nodeSelector:
        kubernetes.io/hostname: ocp-w-1
      desiredState:
        interfaces:
        - name: ens5f0
          type: ethernet
          state: up
          ipv4:
            enabled: true
            dhcp: false
            address:
            - ip: 192.168.100.1
              prefix-length: 24
    ---
    apiVersion: nmstate.io/v1
    kind: NodeNetworkConfigurationPolicy
    metadata:
      name: storage-network-w2
    spec:
      nodeSelector:
        kubernetes.io/hostname: ocp-w-2
      desiredState:
        interfaces:
        - name: ens5f0
          type: ethernet
          state: up
          ipv4:
            enabled: true
            dhcp: false
            address:
            - ip: 192.168.100.2
              prefix-length: 24
    ---
    apiVersion: nmstate.io/v1
    kind: NodeNetworkConfigurationPolicy
    metadata:
      name: storage-network-w3
    spec:
      nodeSelector:
        kubernetes.io/hostname: ocp-w-3
      desiredState:
        interfaces:
        - name: ens5f0
          type: ethernet
          state: up
          ipv4:
            enabled: true
            dhcp: false
            address:
            - ip: 192.168.100.3
              prefix-length: 24
    ---
    apiVersion: nmstate.io/v1
    kind: NodeNetworkConfigurationPolicy
    metadata:
      name: storage-network-w4
    spec:
      nodeSelector:
        kubernetes.io/hostname: ocp-w-4
      desiredState:
        interfaces:
        - name: ens5f0
          type: ethernet
          state: up
          ipv4:
            enabled: true
            dhcp: false
            address:
            - ip: 192.168.100.4
              prefix-length: 24
    EOF
    ```

29. To create the local volume set for the discovery of volumes to be used with the Ceph® cluster, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: local.storage.openshift.io/v1alpha1
    kind: LocalVolumeSet
    metadata:
      name: odf-localvolumeset
      namespace: openshift-local-storage
    spec:
      nodeSelector:
        nodeSelectorTerms:
        - matchExpressions:
          - key: node-role.kubernetes.io/worker
            operator: In
            values:
            - ""
      storageClassName: localblock
      volumeMode: Block
      deviceInclusionSpec:
        deviceMechanicalProperties:
        - NonRotational
        deviceTypes:
        - disk
        minSize: 500Gi
    EOF
    ```

30. To allow the LocalVolumeSet daemon set to run on the tainted VM workload node, run the following:

    ```bash
    ./oc patch localvolumeset odf-localvolumeset \
      -n openshift-local-storage \
      --type=merge \
      --insecure-skip-tls-verify \
      -p '{
        "spec": {
          "tolerations": [
            {
              "key": "vm-workload",
              "operator": "Equal",
              "value": "user-vms",
              "effect": "NoSchedule"
            }
          ]
        }
      }'
    ```

31. To verify discovered volumes, run the following:

    ```bash
    ./oc get pv --insecure-skip-tls-verify | grep localblock
    ```

32. To create the storage cluster, assuming a public range of **10.7.10.0/24,** a storage network CIDR address of **192.168.100.0/24**, and four physical volumes, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: ocs.openshift.io/v1
    kind: StorageCluster
    metadata:
      name: ocs-storagecluster
      namespace: openshift-storage
    spec:
      monDataDirHostPath: /var/lib/rook
      network:
        provider: host
        addressRanges:
          public:
          - 10.7.10.0/24
          cluster:
          - 192.168.100.0/24
      storageDeviceSets:
      - name: ocs-deviceset
        count: 8
        dataPVCTemplate:
          spec:
            storageClassName: localblock
            accessModes:
            - ReadWriteOnce
            volumeMode: Block
            resources:
              requests:
                storage: 1Ti
        portable: false
        replica: 1
    EOF
    ```

33. To allow the Ceph daemon sets to run on the tainted VM workload node, run the following:

    ```bash
    ./oc patch storagecluster ocs-storagecluster \
      -n openshift-storage \
      --type=merge \
      --insecure-skip-tls-verify \
      -p '{
        "spec": {
          "placement": {
            "all": {
              "tolerations": [
                {
                  "key": "vm-workload",
                  "operator": "Equal",
                  "value": "user-vms",
                  "effect": "NoSchedule"
                }
              ]
            }
          }
        }
      }'
    ```

34. To set the default storage class, run the following:

    ```bash
    ./oc patch storageclass ocs-storagecluster-ceph-rbd   -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "true"}}}'  --insecure-skip-tls-verify
    ```

35. To apply the **Tuned** profile, run the following, depending upon the available system memory:

    a. For a system with 500 GB of memory, to set 448 GB of HugePages, run the following:

       ```bash
       ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
       apiVersion: tuned.openshift.io/v1
       kind: Tuned
       metadata:
         name: hugepages-vm-workload
         namespace: openshift-cluster-node-tuning-operator
       spec:
         profile:
         - name: hugepages-vm-workload
           data: |
             [main]
             summary=Hugepages for VM workload node only
             include=openshift-node
             [vm]
             transparent_hugepages=never
             [sysctl]
             vm.nr_hugepages=229376
         recommend:
         - match:
           - label: vm-workload
             value: user-vms
           priority: 30
           profile: hugepages-vm-workload
       EOF
       ```

    b. For a system with 1 TB of memory, to set 956 GHB of HugePages, run the following:

       ```bash
       ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
       apiVersion: tuned.openshift.io/v1
       kind: Tuned
       metadata:
         name: hugepages-vm-workload
         namespace: openshift-cluster-node-tuning-operator
       spec:
         profile:
         - name: hugepages-vm-workload
           data: |
             [main]
             summary=Hugepages for VM workload node only
             include=openshift-node
             [vm]
             transparent_hugepages=never
             [sysctl]
             vm.nr_hugepages=489984
         recommend:
         - match:
           - label: vm-workload
             value: user-vms
           priority: 30
           profile: hugepages-vm-workload
       EOF
       ```

36. To restart the kubelet to pick up the change in HugePages, run the following:

    ```bash
    ./oc debug node/<VM_WORKLOAD_NODE> --insecure-skip-tls-verify  -- chroot /host systemctl restart kubelet
    ```

37. To create the hyperconverged custom resource, run the following:

    ```bash
    ./oc patch hyperconverged kubevirt-hyperconverged -n openshift-cnv  --type=json   -p='[{"op": "add", "path": "/spec/tuningPolicy", "value": "highBurst"}]'  --insecure-skip-tls-verify
    ```

38. To let the virt-handler daemon set run on the tainted VM workload node, run the following:

    ```bash
    ./oc patch daemonset virt-handler -n openshift-cnv --insecure-skip-tls-verify \
      --type=json -p='[{
        "op": "add",
        "path": "/spec/template/spec/tolerations/-",
        "value": {
          "key": "vm-workload",
          "operator": "Equal",
          "value": "user-vms",
          "effect": "NoSchedule"
        }
      }]'
    ```

39. To create the custom machine types specific to each cluster, run the following:

    a. For the Intel Xeon Silver 4314 processor–based cluster with 500 GB of RAM, run the following:

       ```bash
       ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
       apiVersion: instancetype.kubevirt.io/v1beta1
       kind: VirtualMachineClusterInstancetype
       metadata:
         name: m1.8by56-perf
       spec:
         cpu:
           guest: 8
         memory:
           guest: 56Gi
           hugepages:
             pageSize: 2Mi
         nodeSelector:
           vm-workload: user-vms
       ---
       apiVersion: instancetype.kubevirt.io/v1beta1
       kind: VirtualMachineClusterInstancetype
       metadata:
         name: m1.4by28-perf
       spec:
         cpu:
           guest: 4
         memory:
           guest: 28Gi
           hugepages:
             pageSize: 2Mi
         nodeSelector:
           vm-workload: user-vms
       EOF
       ```

    b. For the Intel Xeon 6737P processor–based systems with 1 TB of memory, run the following:

       ```bash
       ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
       apiVersion: instancetype.kubevirt.io/v1beta1
       kind: VirtualMachineClusterInstancetype
       metadata:
         name: m1.6by32-perf
       spec:
         cpu:
           guest: 6
         memory:
           guest: 32Gi
           hugepages:
             pageSize: 2Mi
         nodeSelector:
           vm-workload: user-vms
       ---
       apiVersion: instancetype.kubevirt.io/v1beta1
       kind: VirtualMachineClusterInstancetype
       metadata:
         name: m1.8by64-perf
       spec:
         cpu:
           guest: 8
         memory:
           guest: 64Gi
           hugepages:
             pageSize: 2Mi
         nodeSelector:
           vm-workload: user-vms
       EOF
       ```

40. To enable workload and cluster monitoring, run the following:

    ```bash
    ./oc apply --insecure-skip-tls-verify -f - <<'EOF'
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: cluster-monitoring-config
      namespace: openshift-monitoring
    data:
      config.yaml: |
        enableUserWorkload: true
        prometheusK8s:
          nodeSelector:
            node-role.kubernetes.io/worker: ""
          tolerations: []
        alertmanagerMain:
          nodeSelector:
            node-role.kubernetes.io/worker: ""
    ---
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: user-workload-monitoring-config
      namespace: openshift-user-workload-monitoring
    data:
      config.yaml: |
        prometheus:
          nodeSelector:
            node-role.kubernetes.io/worker: ""
          resources:
            requests:
              cpu: 200m
              memory: 1Gi
            limits:
              cpu: 500m
              memory: 3Gi
        thanosRuler:
          nodeSelector:
            node-role.kubernetes.io/worker: ""
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 200m
              memory: 512Mi
    EOF
    ```

41. To install virtctl on the jump host, run the following:

    ```bash
    VIRTCTL_URL=$(./oc get ConsoleCLIDownload virtctl-clidownloads-kubevirt-hyperconverged \
    -o jsonpath='{.spec.links[?(@.text=="Download virtctl for Linux for x86_64")].href}' \
    --insecure-skip-tls-verify) \
    && curl -kL "$VIRTCTL_URL" -o /tmp/virtctl.tar.gz \
    && tar -xzf /tmp/virtctl.tar.gz -C /tmp \
    && chmod +x /tmp/virtctl \
    && mv /tmp/virtctl ~/virtctl
    ```

## Red Hat OpenShift Cluster Configuration

This section outlines the steps we took to set up and configure the Red Hat Open Shift clusters.

**Table 5. Red Hat® OpenShift® cluster test matrix**

| Component | Intel® Xeon® Silver 4314 Processor–Based Red Hat® OpenShift® Cluster VMs | Intel Xeon 6737P Processor–Based Red Hat OpenShift Cluster VMs |
|---|---|---|
| Topology | 1 control plane + 4 worker nodes | 1 control plane + 4 worker nodes |
| Worker memory | 512 GB | 1 TB |
| HugePages on workload node | 448 GB | 956 GB |
| OS | Red Hat® Enterprise Linux® CoreOS® 4.20 (based on Red Hat Enterprise Linux 9.6) | Red Hat Enterprise Linux CoreOS 4.20 (based on Red Hat Enterprise Linux 9.6) |
| VM instance types | 8 vCPU 56 GB memory | 8 vCPU 56 GB memory, 6 vCPU 32 GB memory |

### Cluster Creation

1. Create a one-control-plane/four-worker-node cluster [using the assisted installer](https://docs.redhat.com/en/documentation/assisted_installer_for_openshift_container_platform/2026/html/installing_openshift_container_platform_with_the_assisted_installer/index).

2. Patch the control plane node to avoid scheduling using the following command:

   ```bash
   ./oc patch scheduler cluster --type=merge  -p '{"spec":{"mastersSchedulable":false}}' --insecure-skip-tls-verify
   ```

3. Install OpenShift operators via the operator hub for:

   a. Local storage operator

   b. NMState operator

   c. OpenShift Data Foundation

   d. OpenShift virtualization hyperconverged

4. Apply storage labels to all four workers by running the following:

   ```bash
   for node in ocp-w-1 ocp-w-2 ocp-w-3 ocp-w-4; do
     ./oc label node $node cluster.ocs.openshift.io/openshift-storage=''
   done
   ```

5. Create a LocalVolumeSet to discover NVMe drives, and then [deploy a storage cluster with host networking](https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.20/html/deploying_openshift_data_foundation_using_bare_metal_infrastructure/deploy-using-local-storage-devices-bm).

6. To label and taint the workload node, run the following:

   ```bash
   ./oc label node ocp-w-2 vm-workload=user-vms
   ./oc adm taint nodes ocp-w-2 vm-workload=user-vms:NoSchedule
   ```

7. Apply a per-worker NodeNetworkConfiguration policy to use a dedicated network for storage traffic.

8. Configure HugePages on the worker node and restart the kubelet on that node.

9. Apply the HighBurst tuning policy to the hyperconverged custom resource by running the following:

   ```bash
   ./oc patch hyperconverged kubevirt-hyperconverged -n openshift-cnv  --type=json    -p='[{"op":"add","path":"/spec/tuningPolicy","value":"highBurst"}]'
   ```

10. [Create VirtualMachineClusterInstanceType resources matching the worker memory size](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/virtualization/creating-a-virtual-machine).

## Windows Server® with Microsoft® SQL Server®

This section describes the test procedures for Windows Server® VMs on the Red Hat OpenShift 4.20 platform clusters.

**Table 2. Windows Server® with Microsoft® SQL Server® test matrix**

| Component | Intel® Xeon® Silver 4314 Processor–Based Red Hat® OpenShift® Cluster VMs | Intel Xeon 6737P Processor–Based Red Hat OpenShift Cluster VMs |
|---|---|---|
| VM count | 8 | 21 |
| vCPU | 8 | 6 |
| Memory | 56 | 32 |
| Storage | 5 x 100 GB (data drives) NTFS, 64 KB allocation unit size<br>1 x 50 GB (boot drive) NTFS, 4 KB allocation unit size<br>1 x 20 GB (TempDB) NTFS, 64 KB allocation unit size | 5 x 100 GB (data drives) NTFS, 64 KB allocation unit size<br>1 x 50 GB (boot drive) NTFS, 4 KB allocation unit size<br>1 x 20 GB (TempDB) NTFS, 64 KB allocation unit size |
| OS | Windows Server® 2019 | Windows Server 2025 |
| Microsoft® SQL Server® version | SQL Server 2019 | SQL Server 2025 |
| Benchmark | HammerDB 5.0 | HammerDB 5.0 |
| Warehouse count | 56 | 56 |
| Virtual user (VU) test | 1, 2, 4, 6, 8, 10, 12, and 16 | 1, 2, 4, 6, 8, 10, 12, and 16 |

1. Create a VM with the configuration details in Table 2 for the given platform under test.

2. [Install Windows Server 2019 or Windows Server 2025](https://learn.microsoft.com/en-us/windows-server/get-started/install-windows-server?tabs=format-ntfs%2Cdesktop-experience&pivots=windows-server-2025), accepting the default settings.

3. [Install SQL Server 2019 or SQL Server 2025](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server-from-the-installation-wizard-setup?view=sql-server-ver17) using the graphical user interface (GUI) and accepting the default settings.

4. [Download, install, and configure the Open Database Connectivity (ODBC) driver for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server?view=sql-server-ver16).

5. To optimize SQL Server, run the following command in SQL Server Management Studio (SSMS):

   ```sql
   sp_configure show_advanced_options,1
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure 'max server memory',28800
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure 'min server memory',24000
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure "default trace enabled",0
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure lightweight_pooling,1
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure max_worker_threads,3000
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure priority_boost,1
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure recovery_interval,32767
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure remote_query_timeout,0
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure set_working_set_size,1
   go
   RECONFIGURE WITH OVERRIDE
   go
   sp_configure network_packet_size,8192
   go
   RECONFIGURE WITH OVERRIDE
   go
   ```

6. To create the test database, run the following command in SSMS:

   ```sql
   CREATE DATABASE TPCC
   ON PRIMARY
   ( NAME='TPCC_Primary',
   FILENAME='G:\Data\TPCC_Prm.mdf',
   SIZE=40960MB,
   FILEGROWTH=0),
   FILEGROUP TPCC_FG1
   ( NAME = 'TPCC_FG1_Dat1',
   FILENAME ='J:\Data\TPCC_FG1_1.ndf',
   SIZE = 40960MB,
   FILEGROWTH=0),
   ( NAME = 'TPCC_FG1_Data2',
   FILENAME =
   'K:\Data\TPCC_FG1_2.ndf',
   SIZE = 40960MB,
   FILEGROWTH=0),
   ( NAME = 'TPCC_FG1_Data 3',
   FILENAME =
   'L:\Data\TPCC_FG1_3.ndf',
   SIZE = 40960MB,
   FILEGROWTH=0)
   LOG ON
   ( NAME='TPCC_log',
   FILENAME =
   'H:\Logs\TPCC.ldf',
   SIZE=61440MB,
   FILEGROWTH=0);
   GO
   ALTER DATABASE TPCC
   MODIFY FILEGROUP TPCC_FG1 DEFAULT;
   GO
   ALTER DATABASE tpcc SET RECOVERY SIMPLE;
   GO
   ALTER DATABASE tpcc SET TORN_PAGE_DETECTION OFF;
   GO
   ALTER DATABASE tpcc SET PAGE_VERIFY NONE;
   GO
   ALTER DATABASE tpcc SET READ_COMMITTED_SNAPSHOT OFF;
   GO
   ALTER DATABASE [TPCC] SET TARGET_RECOVERY_TIME = 600 SECONDS WITH NO_WAIT;
   GO
   ```

7. [Create a new task scheduler start up task to run the following PowerShell script](https://learn.microsoft.com/en-us/windows/win32/taskschd/starting-an-executable-on-system-boot):

   ```powershell
   <####
   Start up script for Windows
   ####>
   $date=(get-date -F 'yyyMMddHHmmss')
   Start-Transcript -Append -NoClobber "C:\pslog\ps_${date}.log"
   sleep -Seconds 180
   $startLog = logman stop "MSSQL"
   Try{
       Do{
           $startProcess = Start-Service -Name MSSQLSERVER
           $mssql = Get-Service -Name MSSQLSERVER -ErrorAction SilentlyContinue
       }
       While($mssql.Status -ne "Running")
   }
   Catch{
       Write-Host "MSSQL Service disabled"
   }
   Try{
       if((Get-Service -Name MSSQLSERVER -ErrorAction SilentlyContinue).status -eq "Running")
       {
           Write-Host "Restoring Database"
           sqlcmd -S Localhost -U sa -P TestPassword1 -Q "RESTORE DATABASE [TPCC] FROM DISK = 'C:\Backup\TPCC.bak' WITH REPLACE;" -C
           sleep -s 120
           Write-Host "Database Restored"
       }
       Write-Host "restarting sql service"
       Stop-Service -Name MSSQLSERVER -ErrorAction SilentlyContinue
       sleep -s 30
       Start-Service -Name MSSQLSERVER -ErrorAction SilentlyContinue
   }
   Catch{
       write-host "Unable to restore the database"
   }
   try {
       if ((Get-Service -Name MSSQLSERVER -ErrorAction SilentlyContinue).status -eq "Running") {
           Write-Host "Creating log directory"
           mkdir "C:\logs\log_${date}"
           $lp = "C:\logs\log_${date}"
           Write-Host "start HammerDB testing"
           Set-Location -Path "C:\Program Files\HammerDB-5.0\"
           logman start "MSSQL"
           sleep -Seconds 5
           #start-process cmd -WindowStyle Maximized -WorkingDirectory "C:\Program Files\HammerDB-5.0\" -argumentlist "/C hammerdbcli auto autoTest.tcl"
           $auto1=start-process cmd -WindowStyle Maximized -argumentlist "/C hammerdbcli auto autotest.tcl"
           sleep -Seconds 8000
           Get-ChildItem -path $env:LOCALAPPDATA\Temp\hammer* | Copy-Item -Destination $lp
           $profileLog=Get-ChildItem -path $env:LOCALAPPDATA\Temp\hdbxt* | Copy-Item -Destination $lp
           logman stop "MSSQL"
           Write-Host "stop HammerDB testing"
       }
   }
   catch {
   Write-Host "Unable to test with Hammerdb"
   }
   Write-Host "collecting logs and stopping test processes"
   $processList=@("hammerdbcli","powershell*","cmd")
   foreach ($p in $processList)
   {
       Get-Process -Name $p | Stop-Process
   }
   $tempFiles = Get-ChildItem -path $env:LOCALAPPDATA\Temp\* | Remove-Item -Recurse -Force
   Stop-Service -Name MSSQLSERVER
   Stop-Transcript
   ```

8. Download HammerDB 5.0 and [build a 56-warehouse schema](https://www.hammerdb.com/docs/ch02s01.html).

9. Back up the database to **C:\\backup\\tpcc.bak**.

10. Shut down the VM and clone it 8 or 16 times, depending on the platform under test.

11. Start the VMs, one at a time, every 30 seconds during the test duration. Run three times, taking the median value.

## Ubuntu® with MySQL®

This section describes the test procedures for Ubuntu® VMs on Red Hat OpenShift 4.20 platform clusters.

**Table 3. Ubuntu® with MySQL® test matrix**

| Component | Intel® Xeon® Silver 4314 Processor–Based Red Hat® OpenShift® Cluster VMs | Intel Xeon 6737P Processor–Based Red Hat OpenShift Cluster VMs |
|---|---|---|
| VM count | 8 | 16 |
| vCPU | 8 | 8 |
| Memory | 56 | 56 |
| Storage | 1 x 50 GB (boot drive)<br>3 x 100 GB (data drives)<br>XFS filesystem | 1 x 50 GB (boot drive)<br>3 x 100 GB (data drives)<br>XFS filesystem |
| OS | Ubuntu® Server 22.04.5 | Ubuntu Server 24.04.4 |
| MySQL® version | MySQL 8.0.45 | MySQL 9.5.0 |
| Benchmark | HammerDB 5.0 | HammerDB 5.0 |
| Warehouse count | 54 | 54 |
| VU test | 1, 2, 4, 6, 8, 10, 12, and 16 | 1, 2, 4, 6, 8, 10, 12, and 16 |

1. Create a VM with the configuration details in Table 3 for the given platform under test.

2. [Install Ubuntu Server 22.04.5 or Ubuntu Server 24.04](https://ubuntu.com/server/docs/tutorial/basic-installation/).

3. [Download](https://downloads.mysql.com/archives/community/) and [install](https://dev.mysql.com/doc/mysql-getting-started/en/) MySQL® 8.0.45 or MySQL 9.5.0 Community Server.

4. Optimize Ubuntu with the following settings:

   a. To disable AppArmor, run the following:

      ```bash
      sudo ln -s /etc/apparmor.d/usr.sbin.mysqld /etc/apparmor.d/disable/
      sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.mysqld
      sudo systemctl restart mysql
      ```

   b. To configure HugePages, run the following:

      ```bash
      echo never > /sys/kernel/mm/transparent_hugepage/enabled
      echo never > /sys/kernel/mm/transparent_hugepage/defrag
      cat > /etc/sysctl.d/99-mysql-hugepages.conf <<'EOF'
      vm.nr_hugepages = 24832
      vm.hugetlb_shm_group = 110
      EOF
      ```

   c. To configure MySQL resource limits, run the following:

      ```bash
      mkdir -p /etc/systemd/system/mysql.service.d
      cat > /etc/systemd/system/mysql.service.d/override.conf <<'EOF'
      [Service]
      LimitNOFILE=65536
      LimitMEMLOCK=infinity
      EOF
      systemctl daemon-reload
      cat > /etc/security/limits.d/mysql.conf <<'EOF'
      mysql    soft    memlock     unlimited
      mysql    hard    memlock     unlimited
      mysql    soft    nofile      65536
      mysql    hard    nofile      65536
      EOF
      ```

   d. Optimize MySQL with the following settings

   e. Update **/etc/mysql/my.cnf** with the following settings:

      ```ini
      !includedir /etc/mysql/conf.d/
      # General Configuration (applies to MySQL 8.0.45 and MySQL 9.5.0)
      #
      [client-server]
      [mysqld]
      tmpdir = /mysql/tmp
      innodb_log_group_home_dir = /mysql/logs/
      large-pages
      max_connections=4000
      table_open_cache=8000
      table_open_cache_instances=16
      back_log=1500
      default_password_lifetime=0
      performance_schema=OFF
      max_prepared_stmt_count=128000
      skip-log-bin
      character_set_server=latin1
      collation_server=latin1_swedish_ci
      transaction_isolation=READ-COMMITTED
      innodb_file_per_table
      innodb_open_files=4000
      innodb_buffer_pool_size=45872M
      innodb_buffer_pool_instances=16
      innodb_log_buffer_size=64M
      innodb_doublewrite=0
      innodb_thread_concurrency=0
      innodb_flush_log_at_trx_commit=0
      join_buffer_size=32K
      sort_buffer_size=32K
      innodb_use_native_aio=1
      innodb_stats_persistent=0
      innodb_spin_wait_delay=25
      innodb_max_purge_lag_delay=300000
      innodb_max_purge_lag=10000
      innodb_flush_method=O_DIRECT_NO_FSYNC
      innodb_checksum_algorithm=crc32
      innodb_io_capacity=4000
      innodb_io_capacity_max=8000
      innodb_lru_scan_depth=9000
      innodb_read_only=0
      innodb_page_cleaners=16
      innodb_undo_log_truncate=off
      innodb_flush_neighbors=0
      innodb_read_io_threads=16
      innodb_write_io_threads=16
      innodb_purge_threads=8
      innodb_change_buffering=all
      innodb_max_dirty_pages_pct=95
      innodb_max_dirty_pages_pct_lwm=0
      innodb_adaptive_flushing=0
      innodb_flushing_avg_loops=1000
      innodb_redo_log_capacity=16G
      ```

5. Download HammerDB 5.0 and [build a 54-warehouse schema](https://www.hammerdb.com/docs/ch02s01.html).

6. Back up the database to **/backup/tpcc.sql**.

7. Shut down the VM and clone 8 or 16 times, depending on the platform under test.

8. Start the VMs, one at a time, every 30 seconds during the test duration. Run three times, taking the median value.

## Ubuntu with PostgreSQL®

This section describes the test procedures for Ubuntu VM on Red Hat OpenShift 4.20 platform clusters.

**Table 4. Ubuntu® with PostgreSQL® test matrix**

| Component | Intel® Xeon® Silver 4314 Processor–Based Red Hat® OpenShift® Cluster VMs | Intel Xeon 6737P Processor–Based Red Hat OpenShift Cluster VMs |
|---|---|---|
| VM count | 8 | 16 |
| vCPU | 8 | 8 |
| Memory | 56 | 56 |
| Storage | 1 x 50 GB (boot drive)<br>3 x 100 GB (data drives)<br>XFS filesystem | 1 x 50 GB (boot drive)<br>3 x 100 GB (data drives)<br>XFS filesystem |
| OS | Ubuntu Server 22.04.5 | Ubuntu Server 24.04.4 |
| PostgreSQL® version | PostgreSQL 13 | PostgreSQL 17 |
| Benchmark | HammerDB 5.0 | HammerDB 5.0 |
| Warehouse count | 54 | 54 |
| VU test | 1, 2, 4, 6, 8, 10, 12, and 16 | 1, 2, 4, 6, 8, 10, 12, and16 |

1. Create a VM with the configuration details in Table 4 for the given platform under test.

2. Install [Ubuntu Server 22.04.5 or Ubuntu Server 24.04](https://ubuntu.com/server/docs/tutorial/basic-installation/).

3. Download and install PostgreSQL 13 or PostgreSQL 17 from the [PGDG apt repository](https://www.postgresql.org/download/linux/ubuntu/).

4. Optimize Ubuntu with the following settings:

   a. To disable AppArmor, run the following:

      ```bash
      systemctl disable apparmor
      systemctl stop apparmor
      ```

   b. To configure HugePages, run the following:

      ```bash
      echo never > /sys/kernel/mm/transparent_hugepage/enabled
      echo never > /sys/kernel/mm/transparent_hugepage/defrag
      cat > /etc/sysctl.d/99-postgres-hugepages.conf <<'EOF'
      vm.nr_hugepages = 7700
      vm.hugetlb_shm_group = <postgres GID>
      EOF
      ```

   c. To configure PostgreSQL resource limits, run the following:

      ```bash
      mkdir -p /etc/systemd/system/postgresql.service.d
      cat > /etc/systemd/system/postgresql.service.d/override.conf <<'EOF'
      [Service]
      LimitNOFILE=65536
      LimitMEMLOCK=infinity
      EOF
      systemctl daemon-reload

      cat > /etc/security/limits.d/postgres.conf <<'EOF'
      postgres    soft    memlock     unlimited
      postgres    hard    memlock     unlimited
      postgres    soft    nofile      65536
      postgres    hard    nofile      65536
      EOF
      ```

   d. To relocate the WAL directory, run the following:

      ```bash
      systemctl stop postgresql
      mv /pg/data/main/pg_wal /pg/log/pg_wal
      ln -s /pg/log/pg_wal /pg/data/main/pg_wal
      chown -h postgres:postgres /pg/data/main/pg_wal
      systemctl start postgresql
      ```

5. Specify the following PostgreSQL settings:

   ```ini
   shared_buffers = 14GB
   huge_pages = on
   temp_buffers = 128MB
   work_mem = 16MB
   maintenance_work_mem = 1GB
   effective_cache_size = 40GB
   max_connections = 256
   listen_addresses = '*'
   max_worker_processes = 8
   max_parallel_workers = 0
   max_parallel_workers_per_gather = 0
   max_parallel_maintenance_workers = 2
   fsync = off
   synchronous_commit = off
   full_page_writes = off
   wal_buffers = 512MB
   max_wal_size = 100GB
   min_wal_size = 1GB
   checkpoint_timeout = 1d
   checkpoint_completion_target = 0.9
   log_checkpoints = on
   bgwriter_lru_maxpages = 0
   bgwriter_flush_after = 0
   effective_io_concurrency = 200
   random_page_cost = 1.1
   autovacuum = off
   wal_level = minimal
   max_wal_senders = 0
   log_min_messages = error
   log_min_duration_statement = -1
   ```

6. Download HammerDB 5.0 and [build a 54-warehouse schema](https://www.hammerdb.com/docs/ch02s01.html).

7. Back up the database to **/backup/tpcc.sql**.

8. Shut down the VM and clone 8 or 16 times, depending on the platform under test.

9. Start the VMs. Run each HammerDB VU count three times, taking the median value.

## Legal Notices and Disclaimers

The analysis in this document was done by Prowess Consulting and commissioned by Red Hat.

Performance results are based on Prowess Consulting's testing using the configurations shown here. Any difference in system hardware or software design or configuration may affect actual performance.

Prowess and the Prowess logo are trademarks of Prowess Consulting, LLC.

Copyright © 2026 Prowess Consulting, LLC. All rights reserved.

Other trademarks are the property of their respective owners.

1126/260113
