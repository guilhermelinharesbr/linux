# NFS

---

### Sumário
- [Definição](#definição)
- [Pacotes de instalação](#pacotes-de-instalação)
- [Comandos](#comandos)
- [Diretórios](#diretórios)
- [Arquivos](#arquivos)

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
