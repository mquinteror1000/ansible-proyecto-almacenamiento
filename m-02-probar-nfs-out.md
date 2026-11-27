## salida del playbook p-02-probar-nfs.yml
Este playbook configura nfs-utils en los pworkers del cluster del proyecto y realiza un montaje de prueba

```shellsession
root@fed45:~/ansible-proyecto/almacenamiento# ansible-playbook p-02-probar-nfs.yml

PLAY [Probar montaje y escritura NFS en todos los nodos] ***********************************************************************************************************************************************************

TASK [Gathering Facts] *********************************************************************************************************************************************************************************************
ok: [pworker2]
ok: [pworker1]
ok: [pworker3]

TASK [Asegurar que nfs-utils está instalado en todos los nodos] ****************************************************************************************************************************************************
ok: [pworker1]
ok: [pworker2]
ok: [pworker3]

TASK [Montar recurso NFS temporalmente] ****************************************************************************************************************************************************************************
changed: [pworker3]
changed: [pworker1]
changed: [pworker2]

TASK [Crear archivo de prueba único por nodo] **********************************************************************************************************************************************************************
changed: [pworker2]
changed: [pworker1]
changed: [pworker3]

TASK [Verificar archivo creado] ************************************************************************************************************************************************************************************
changed: [pworker2]
changed: [pworker1]
changed: [pworker3]

TASK [Mostrar resultado de ls -l] **********************************************************************************************************************************************************************************
ok: [pworker1] => {
    "msg": "-rw-r--r--. 1 root root 0 nov 26 18:25 /mnt/prueba-pworker1.txt"
}
ok: [pworker2] => {
    "msg": "-rw-r--r--. 1 root root 0 nov 26 18:25 /mnt/prueba-pworker2.txt"
}
ok: [pworker3] => {
    "msg": "-rw-r--r--. 1 root root 0 nov 26 18:25 /mnt/prueba-pworker3.txt"
}

TASK [Eliminar archivo de prueba] **********************************************************************************************************************************************************************************
changed: [pworker1]
changed: [pworker3]
changed: [pworker2]

TASK [Desmontar /mnt] **********************************************************************************************************************************************************************************************
changed: [pworker2]
changed: [pworker1]
changed: [pworker3]

PLAY RECAP *********************************************************************************************************************************************************************************************************
pworker1                   : ok=8    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
pworker2                   : ok=8    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
pworker3                   : ok=8    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

```
