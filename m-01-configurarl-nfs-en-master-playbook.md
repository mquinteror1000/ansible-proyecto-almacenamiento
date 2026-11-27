## playbook para configurar almecenamiento nfs en pmaster
```yaml
---
- name: Configurar servidor NFS en pmaster del proyecto
  hosts: pmaster
  become: true
  vars:
    nfs_dir: /srv/nfs/k8s
    nfs_network: 172.27.0.0/16
    nfs_opts: rw,async,no_subtree_check,no_root_squash,no_wdelay

  tasks:
    - name: Instalar paquete nfs-utils
      ansible.builtin.dnf:
        name: nfs-utils
        state: present

    - name: Crear directorio NFS con permisos 0777
      ansible.builtin.file:
        path: "{{ nfs_dir }}"
        state: directory
        mode: "0777"

    - name: Configurar exportación en /etc/exports
      ansible.builtin.lineinfile:
        path: /etc/exports
        regexp: "^{{ nfs_dir }}\\s+"
        line: "{{ nfs_dir }} {{ nfs_network }}({{ nfs_opts }})"
        create: true
      notify: Recargar exportaciones NFS

    - name: Habilitar e iniciar el servicio nfs-server
      ansible.builtin.systemd_service:
        name: nfs-server
        state: started
        enabled: true

    - name: Abrir servicios NFS en firewalld
      ansible.builtin.command: >
        firewall-cmd --permanent --add-service=nfs --add-service=rpc-bind --add-service=mountd
      notify: Recargar firewalld

  handlers:
    - name: Recargar exportaciones NFS
      ansible.builtin.command: exportfs -rav

    - name: Recargar firewalld
      ansible.builtin.command: firewall-cmd --reload

```
