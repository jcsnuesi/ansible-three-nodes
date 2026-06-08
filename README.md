# Vagrant + Ansible Three-Node Lab / Laboratorio de Tres Nodos con Vagrant + Ansible

This repository contains a small Vagrant and Ansible lab with three Ubuntu virtual machines: one controller node and two managed nodes. The controller runs Ansible locally and uses the inventory in this project to configure or test connectivity against the managed nodes.

Este repositorio contiene un laboratorio pequeño con Vagrant y Ansible usando tres máquinas virtuales Ubuntu: un nodo controlador y dos nodos administrados. El controlador ejecuta Ansible localmente y usa el inventario de este proyecto para configurar o probar conectividad contra los nodos administrados.

## Topology / Topología

| Machine / Máquina | Role / Rol | Private IP / IP privada |
| --- | --- | --- |
| `controller` | Ansible controller / Controlador Ansible | `172.17.177.11` |
| `node1` | Managed node / Nodo administrado | `172.17.177.21` |
| `node2` | Managed node / Nodo administrado | `172.17.177.22` |

The Vagrant box used by all machines is `bento/ubuntu-22.04`.

La box de Vagrant usada por todas las máquinas es `bento/ubuntu-22.04`.

## Project Files / Archivos del Proyecto

| File / Archivo | Description / Descripción |
| --- | --- |
| `Vagrantfile` | Defines the three virtual machines, private networks, and the `ansible_local` provisioner for the controller. / Define las tres máquinas virtuales, redes privadas y el aprovisionador `ansible_local` para el controlador. |
| `inventory` | Ansible inventory with the controller and managed nodes. / Inventario de Ansible con el controlador y los nodos administrados. |
| `ansible.cfg` | Disables host key checking and configures SSH options for Ansible. / Desactiva la verificación de host key y configura opciones SSH para Ansible. |
| `example.yml` | Example playbook that downloads the latest WordPress ZIP file after validating its SHA1 checksum. / Playbook de ejemplo que descarga el ZIP más reciente de WordPress después de validar su checksum SHA1. |
| `Notas.txt` | Original setup notes and troubleshooting details. / Notas originales de configuración y resolución de problemas. |

## Requirements / Requisitos

English:

- Vagrant installed.
- VirtualBox installed.
- Internet access to download the Vagrant box and WordPress package.
- A terminal capable of running Vagrant commands.

Español:

- Vagrant instalado.
- VirtualBox instalado.
- Acceso a Internet para descargar la box de Vagrant y el paquete de WordPress.
- Una terminal capaz de ejecutar comandos de Vagrant.

## Quick Start / Inicio Rápido

English:

1. Start the virtual machines:

   ```bash
   vagrant up
   ```

2. Connect to the controller machine:

   ```bash
   vagrant ssh controller
   ```

3. Copy the project files and generated private keys from the shared `/vagrant` folder to `/home/vagrant`:

   ```bash
   sudo cp /vagrant/ansible.cfg .
   sudo cp /vagrant/.vagrant/machines/node1/virtualbox/private_key node1privatekey
   sudo cp /vagrant/.vagrant/machines/node2/virtualbox/private_key node2privatekey
   sudo cp /vagrant/inventory .
   sudo cp /vagrant/example.yml .
   ```

4. Fix permissions and ownership for the private keys:

   ```bash
   sudo chmod 600 /home/vagrant/node1privatekey
   sudo chmod 600 /home/vagrant/node2privatekey
   sudo chown vagrant node1privatekey node2privatekey
   ```

5. Export the local Ansible configuration file:

   ```bash
   export ANSIBLE_CONFIG=ansible.cfg
   ```

6. Test Ansible connectivity:

   ```bash
   ansible all -i inventory -m ping
   ansible node1 -i inventory -m ping
   ansible nodes -i inventory -m ping
   ```

7. Run the example playbook:

   ```bash
   ansible-playbook --inventory-file=inventory -v example.yml
   ```

Español:

1. Inicia las máquinas virtuales:

   ```bash
   vagrant up
   ```

2. Entra al nodo controlador:

   ```bash
   vagrant ssh controller
   ```

3. Copia los archivos del proyecto y las claves privadas generadas desde la carpeta compartida `/vagrant` hacia `/home/vagrant`:

   ```bash
   sudo cp /vagrant/ansible.cfg .
   sudo cp /vagrant/.vagrant/machines/node1/virtualbox/private_key node1privatekey
   sudo cp /vagrant/.vagrant/machines/node2/virtualbox/private_key node2privatekey
   sudo cp /vagrant/inventory .
   sudo cp /vagrant/example.yml .
   ```

4. Corrige permisos y propietario de las claves privadas:

   ```bash
   sudo chmod 600 /home/vagrant/node1privatekey
   sudo chmod 600 /home/vagrant/node2privatekey
   sudo chown vagrant node1privatekey node2privatekey
   ```

5. Exporta el archivo local de configuración de Ansible:

   ```bash
   export ANSIBLE_CONFIG=ansible.cfg
   ```

6. Prueba la conectividad con Ansible:

   ```bash
   ansible all -i inventory -m ping
   ansible node1 -i inventory -m ping
   ansible nodes -i inventory -m ping
   ```

7. Ejecuta el playbook de ejemplo:

   ```bash
   ansible-playbook --inventory-file=inventory -v example.yml
   ```

## Inventory Details / Detalles del Inventario

English:

The inventory defines the controller as a local Ansible host and groups `node1` and `node2` under the `nodes` group:

```ini
controller ansible_connection=local
node1      ansible_host=172.17.177.21 ansible_ssh_pass=vagrant ansible_ssh_private_key_file=/home/vagrant/node1privatekey
node2      ansible_host=172.17.177.22 ansible_ssh_pass=vagrant ansible_ssh_private_key_file=/home/vagrant/node2privatekey

[nodes]
node[1:2]
```

Español:

El inventario define el controlador como host local de Ansible y agrupa `node1` y `node2` dentro del grupo `nodes`:

```ini
controller ansible_connection=local
node1      ansible_host=172.17.177.21 ansible_ssh_pass=vagrant ansible_ssh_private_key_file=/home/vagrant/node1privatekey
node2      ansible_host=172.17.177.22 ansible_ssh_pass=vagrant ansible_ssh_private_key_file=/home/vagrant/node2privatekey

[nodes]
node[1:2]
```

## Example Playbook / Playbook de Ejemplo

English:

The `example.yml` playbook runs against all hosts with privilege escalation enabled. It retrieves the official SHA1 checksum for the latest WordPress ZIP package and then downloads the file to:

```text
/home/vagrant/wordpress.zip
```

Español:

El playbook `example.yml` se ejecuta contra todos los hosts con elevación de privilegios activada. Obtiene el checksum SHA1 oficial del ZIP más reciente de WordPress y luego descarga el archivo en:

```text
/home/vagrant/wordpress.zip
```

## SSH and Windows Shared Folder Notes / Notas sobre SSH y la Carpeta Compartida en Windows

English:

When using `ansible_local`, SSH key permissions can fail if the keys are read directly from the shared `/vagrant` folder, especially on Windows hosts. For that reason, the private keys are copied into `/home/vagrant`, permissions are set to `600`, and ownership is assigned to the `vagrant` user.

The inventory also includes `ansible_ssh_pass=vagrant`. This is useful for this lab because of SSH behavior with the selected Vagrant box, but it is not recommended for production environments.

Español:

Al usar `ansible_local`, los permisos de las claves SSH pueden fallar si las claves se leen directamente desde la carpeta compartida `/vagrant`, especialmente en hosts Windows. Por esa razón, las claves privadas se copian dentro de `/home/vagrant`, se configuran con permisos `600` y se asigna el propietario al usuario `vagrant`.

El inventario también incluye `ansible_ssh_pass=vagrant`. Esto es útil para este laboratorio debido al comportamiento SSH con la box de Vagrant seleccionada, pero no se recomienda para entornos de producción.

## Useful Commands / Comandos Útiles

| Action / Acción | Command / Comando |
| --- | --- |
| Start the lab / Iniciar el laboratorio | `vagrant up` |
| SSH into controller / Entrar al controlador | `vagrant ssh controller` |
| SSH into node1 / Entrar a node1 | `vagrant ssh node1` |
| SSH into node2 / Entrar a node2 | `vagrant ssh node2` |
| Test all hosts / Probar todos los hosts | `ansible all -i inventory -m ping` |
| Test managed nodes / Probar nodos administrados | `ansible nodes -i inventory -m ping` |
| Run the playbook / Ejecutar el playbook | `ansible-playbook --inventory-file=inventory -v example.yml` |
| Stop machines / Apagar máquinas | `vagrant halt` |
| Destroy machines / Eliminar máquinas | `vagrant destroy` |

## Troubleshooting / Resolución de Problemas

English:

- If Ansible reports `UNPROTECTED PRIVATE KEY FILE`, verify that the private keys were copied to `/home/vagrant` and that `chmod 600` was applied.
- If Ansible cannot read the private keys, verify ownership with `ls -l` and run `sudo chown vagrant node1privatekey node2privatekey`.
- If host key verification fails, confirm that `ANSIBLE_CONFIG=ansible.cfg` is exported and that `host_key_checking = False` is present in `ansible.cfg`.
- If provisioning fails during `vagrant up`, connect to the controller and run the manual commands from the Quick Start section.

Español:

- Si Ansible muestra `UNPROTECTED PRIVATE KEY FILE`, verifica que las claves privadas se copiaron a `/home/vagrant` y que se aplicó `chmod 600`.
- Si Ansible no puede leer las claves privadas, verifica el propietario con `ls -l` y ejecuta `sudo chown vagrant node1privatekey node2privatekey`.
- Si falla la verificación de host key, confirma que `ANSIBLE_CONFIG=ansible.cfg` está exportado y que `host_key_checking = False` existe en `ansible.cfg`.
- Si el aprovisionamiento falla durante `vagrant up`, entra al controlador y ejecuta los comandos manuales de la sección de Inicio Rápido.

## Cleanup / Limpieza

English:

To stop the machines without deleting them:

```bash
vagrant halt
```

To delete the virtual machines and start from scratch later:

```bash
vagrant destroy
```

Español:

Para apagar las máquinas sin eliminarlas:

```bash
vagrant halt
```

Para eliminar las máquinas virtuales y empezar desde cero más adelante:

```bash
vagrant destroy
```
