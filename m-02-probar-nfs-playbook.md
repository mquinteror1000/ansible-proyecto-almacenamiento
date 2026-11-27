## playbook p-02-probar-nfs.yml que prueba que nfs-utils este instalado en los pworkers y hace un montaje de prueba

```yml
---
- name: Probar montaje y escritura NFS en todos los nodos
  hosts: pworkers
  become: true
  vars:
    nfs_server: pmaster
    nfs_export: /srv/nfs/k8s
    mount_point: /mnt
    test_file: "{{ mount_point }}/prueba-{{ inventory_hostname }}.txt"

  tasks:
    - name: Asegurar que nfs-utils está instalado en todos los nodos
      ansible.builtin.dnf:
        name: nfs-utils
        state: present

    - name: Ejecutar prueba de montaje, escritura y limpieza
      block:
        - name: Montar recurso NFS temporalmente
          ansible.builtin.command: "mount -t nfs -o nfsvers=4.1 {{ nfs_server }}:{{ nfs_export }} {{ mount_point }}"

        - name: Crear archivo de prueba único por nodo
          ansible.builtin.file:
            path: "{{ test_file }}"
            state: touch

        - name: Verificar archivo creado
          ansible.builtin.command: "ls -l {{ test_file }}"
          register: ls_output

        - name: Mostrar resultado de ls -l
          ansible.builtin.debug:
            msg: "{{ ls_output.stdout }}"

        - name: Eliminar archivo de prueba
          ansible.builtin.file:
            path: "{{ test_file }}"
            state: absent

      always:
        - name: Desmontar /mnt
          ansible.builtin.command: "umount {{ mount_point }}"
          failed_when: false

```
