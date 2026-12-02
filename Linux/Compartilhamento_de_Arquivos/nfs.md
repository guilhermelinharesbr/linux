# NFS

---

### Sumário
- [Definição](#definição)
- [Pacotes de instalação](#pacotes-de-instalação)
- [Comandos](#comandos)
- [Diretórios](#diretórios)
- [Arquivos](#arquivos)
- [Serviços/Portas](#serviçosportas)
- [Versões](#versões)

---

#### Definição

O protocolo **NFS** (Network File System) é um protocolo de sistema de arquivos distribuído que permite acessar arquivos e diretórios em outra máquina pela rede como se fossem locais. Criado pela Sun Microsystems em 1984, ele funciona no modelo cliente-servidor e é muito comum em ambientes Linux e UNIX.

---

#### Pacotes de instalação

Derivados do Debian:
```bash
apt install rpcbind nfs-common nfs-kernel-server
```

Derivados do Red Hat:
```bash
dnf install rpcbind nfs-utils
ou
yum install rpcbind nfs-utils
```

---

#### Comandos

- **systemctl** start|stop|status|restart **rpcbind nfs-server** -> Para administrar os serviços.
- **showmount -e** -> Mostra a lista de exportação do servidor NFS.
- **showmount -e** [ip do servidor] -> Mostra a lista de exportação do servidor NFS disponíveis neste cliente.
- **exportfs** -> Lista o que está montado no momento.
- **exportfs -a** -> A opção **-a** _export_ or _unexport_ all directories. Com este comando disponibiliza todos os diretórios. Eles ficarão sempre disponíveis no servidor de arquivos, mesmo que reinicie o sistema.
- **exportfs -v** -> A opção **-v** vem de _verbose_. When exporting or unexporting, show what's going on. When displaying the current export list, also display the list of export options. Mostra um resumo da configuração do arquivo _/etc/exports_.
- **exportfs -r** -> Para que as alterações entrem em produção é preciso usar este comando.
A opção **-r** vem de _reexport_.  Reexport all directories, synchronizing /var/lib/nfs/etab with /etc/exports and files under /etc/exports.d. This option removes entries in /var/lib/nfs/etab  which have been deleted from /etc/exports or files under /etc/exports.d, and removes any entries from the kernel export table which are no longer valid.
- **exportfs -ua** -> A opção **-u** vem de _unexport_ one or more directories. Quando junta-se as opções **-ua** é para remover a exportação de todos os diretórios. Similar ao comando umount.
- **exportfs 192.168.1.229:/etc/ -o ro,sync** -> Para compartilhar temporariamente, ou seja, se reiniciar o sistema este compartilhamento não iniciará montado. Neste caso foi compartilhado o diretório /etc/ da máquina de IP 192.168.1.226(servidor) para a máquina de IP 192.168.1.229(cliente).
- **mount -t nfs 10.40.20.226:/opt/nfs /mnt/nfs** -> Similar como se monta um file system, que é usando o comando mount e o arquivo /etc/fstab, o NFS usa o comando mount, o arquivo /etc/exports e o arquivo /etc/fstab.
- **df -Th** -> Para verficar se os compartilhamentos foram montados.
- **grep nfs /proc/mounts** -> Mostra diversas informações, como nome do compartilhamento, onde está montado, versão do NFS, etc.
- **mount | grep nfs** -> Mostra diversas informações, como nome do compartilhamento, onde está montado, versão do NFS, etc.
- **nfsstat** -> Lista estatísticas do NFS.
- **nfsstat -s** -> A opção **-s** show NFS server statistics. Os dados coletados pelo nfsstat são cumulativos, ou seja, quanto mais usar o NFS mais dados terá para observar.
- **nfsstat -l** -> A opção **-l** prints stats in _list_ format.
- **nfsstat -m** -> A opção **-m** show statistics on _mounted_ NFS filesystems.
- **nfsstat -c** -> A opção **-c** show NFS _client_ statistics.
- **nfsstat -3** -> A opção **3** show NFS version 3 statistics.
- **nfsstat -4** -> A opção **4** show NFS version 4 statistics.
- **journalctl -u rpcbind ; journalctl -u nfs-server ; journalctl -u nfs-mountd** ou **journalctl -u nfs-server -f** ou **journalctl -u nfs-server -n 50** -> Derivados do Red Hat/Debian. Para verificar os logs do NFS.

---

#### Diretórios

Nesta seção serão mostrados os principais diretórios usados pelo NFS:

- **/etc/exports.d/** -> Derivados do Red Hat. Diretório onde podem ficar configurações extras ao arquivo _/etc/exports_.
- **/etc/**	-> Derivados do Red Hat 8 ou superiores. Diretório onde fica o arquivo _nfs.conf_.
- **/etc/sysconfig/** -> Derivados do Red Hat 7 ou anterioes. Diretório onde fica o arquivo _nfs_.
- **/etc/default/** -> Derivados do Debian. Diretório onde ficam os arquivos _nfs-common_ e _nfs-kernel-server_.

---

#### Arquivos

Nesta seção serão mostrados os principais arquivos usados pelo NFS:

- **/etc/exports** -> Derivados do Red Hat/Debian. Principal arquivo de configuração.
- **/etc/nfs.conf** -> Derivados do Red Hat 8 ou superiores. Arquivo com algumas configurações do NFS.
- **/etc/sysconfig/nfs** -> Derivados do Red Hat 7 ou anterioes. Arquivo com algumas configurações do NFS.
- **/etc/default/nfs-common** -> Derivados do Debian. Arquivo com algumas configurações do NFS.
- **/etc/default/nfs-kernel-server** -> Derivados do Debian. Arquivo com algumas configurações do NFS.
- **/var/lib/nfs/etab** -> Arquivo que é alimentado quando se tem algum compartilhamento NFS disponível no servidor.
**/etc/fstab** -> Caso deseje que o compartilhamento do NFS já suba com o sistema operacional.
**/var/log/syslog** -> Derivados do Debian. Arquivo de log do sistema, pois o NFS não tem arquivo do log próprio. No Red Hat 8 em diante usa-se por padrão o journalctl, nos derivados do Debian também pode-se usar o journalctl. Ex: tail -f /var/log/syslog. 

---

#### Serviços/Portas

- **ps aux | grep -E "rpc|nfs"** -> Derivados do Red Hat/Debian. Para ver se o daemon nfsd está em execução e o rpcbind.
- **rpcinfo -p** -> Mostra os serviços que estão funcionando, incluindo o mountd e o portmapper, também informa a porta. 
    - Ex: o nfs rodando rodando na porta 2049(TCP/UDP) e o portmapper/rpcbind na 111(TCP/UDP).

---

#### Versões

O NFSv1 foi lançado em 1984.

A versão mais recente é a NFSv4.2 de 2016.

---
