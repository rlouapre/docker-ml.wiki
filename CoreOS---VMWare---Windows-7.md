coreos / VMWare with Windows 7  
```
#cloud-config

users:
  - name: core
ssh_authorized_keys:
    - ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDTjvlPoFHm4MPpHxMR1DsK7Ue8aooq7NegYISHpZt9bgFcGKGdm4WZoORX6t4beKrIn47Qh0Oh/z+5c7dWy3COd/cM3GbGccMbpEMR6o8JT4xybn5oa7z/YccvBOwYwjPH6qy+Zf1GLVjZiDVETK69NiGSZiFvqW8WLwa2aWRan2HrMT/yHZHrE7bpEpBFhxs5q/z8NURuQ1RwOXnQBbEfUOcgc9G+XDqBCD24VjgFs8KsmFAQy+og6ofcqFa44QmGEKkcUsfMtpgJOuNHJsOsZSQgjNpvjUt/xFxh5hcWmdveubXE/4Nn9ILsEbCqYRS018qB9HmSD3WD/wpliLOF rlouapre@HP8470-2363

coreos:
  units:
    - name: etcd.service
      command: start
    - name: fleet.service
      command: start
    - name: vmtoolsd.service
      command: start
      content: |
        [Unit]
        Description=VMware Tools Agent
        Documentation=http://open-vm-tools.sourceforge.net/
        ConditionVirtualization=vmware

        [Service]
        ExecStartPre=/usr/bin/ln -sfT /usr/share/oem/vmware-tools /etc/vmware-tools
        ExecStart=/usr/share/oem/bin/vmtoolsd
        TimeoutStopSec=5
    - name: mnt-share.mount
      command: start
      content: |
        [Unit]
        Description=Mount share from host
        Requires=vmtoolsd.service
        Conflicts=umount.target
        After=vmtoolsd.service
        Before=local-fs.target umount.target
        [Mount]
        What=//192.168.186.1/Share2
        Where=/mnt/share
        Type=cifs
        Options=vers=2.1,username=XXX,domain=XXX,password=XXX,file_mode=0777,dir_mode=0777,rw,iocharset=utf8
  oem:
    bug-report-url: "https://github.com/coreos/bugs/issues"
    id: vmware
    name: VMWare
    version-id: "9.4.6"
  etcd:
    name: coreos0
    discovery: https://discovery.etcd.io/afcb721d3550bc4e57029c5b0646cb23

```  

Run ml7 container:  
```
docker run -d --name ml7 -p 8000:8000 -p 8001:8001 -p 8002:8002 -p 9305:9305 -p 9306:9306 -v /mnt/share/ml:/var/opt/MarkLogic rlouapre/centos6-ml:7.0-4
```