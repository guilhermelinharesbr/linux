# SAMBA

---

### Sumário
- [Definição](#definição)
- [Site oficial](#site-oficial)
- [Pacotes de instalação](#pacotes-de-instalação)
- [Comandos](#comandos)
- [Diretórios](#diretórios)
- [Arquivos](#arquivos)
- [Serviços/Portas](#serviçosportas)
- [Versões](#versões)

---

#### Definição

O **Samba** é a implementação de código aberto mais rica em recursos dos protocolos SMB e Active Directory para sistemas Linux e UNIX.

O Samba fornece serviços de arquivo e impressão seguros, estáveis ​​e rápidos para todos os clientes que utilizam SMB e outros protocolos AD, como LDAP e Kerberos.

---

#### Site Oficial

- [Samba site oficial](https://www.samba.org/)

---

#### Pacotes de instalação

Derivados do Debian:
```bash
apt install samba samba-client
```

Derivados do Red Hat:
```bash
dnf install samba samba-client
ou
yum install samba samba-client
```

---

#### Comandos

- **testparm** -> Testa a sintaxe do arquivo _/etc/samba/smb.conf_.
- **testparm -V** -> Informa a versão do Samba.

---

#### Diretórios

Nesta seção serão mostrados os principais diretórios usados pelo SAMBA:

- **/etc/samba/** -> Derivados do Red Hat/Debian. Principal diretório.
- **/var/log/samba/** -> Derivados do Red Hat/Debian. Diretório onde ficam os logs.

---

#### Arquivos

Nesta seção serão mostrados os principais arquivos usados pelo SAMBA:

- **/etc/samba/smb.conf** -> Derivados do Red Hat/Debian. Principal arquivo de configuração.
- **/var/log/samba/log.nmbd** -> Derivados do Red Hat/Debian. Arquivo de log do _nmb_.
- **/var/log/samba/log.smbd** -> Derivados do Red Hat/Debian. Arquivo de log do _smb_.
- **/var/log/samba/log.winbindd** -> Derivados do Red Hat/Debian. Arquivo de log do _winbind_.
- **/etc/samba/lmhosts** -> Derivados do Red Hat. O mapeamento de IP e nomes é feito a partir do arquivo /etc/samba/Imhosts. Este arquivo é muito parecido com o /etc/hosts do Linux, no qual o IP é seguido do nome da máquina.

---

#### Serviços/Portas

- **ps aux | grep smb** -> Derivados do Red Hat. O serviço **smb** e daemon é _smbd_.
Derivados do Debian. O _serviço e o daemon_ se chamam **smbd**.
- **ps aux | grep nmb** -> Derivados do Red Hat. O serviço **nmb** e daemon é _nmbd_.
Derivados do Debian. O _serviço e o daemon_ se chamam **nmbd**.
- **ps aux | grep winbind** -> Derivados do Red Hat/Debian. O serviço **winbind** e daemon é **winbindd**.

---

#### Versões

O Samba foi lançado em 1992.

A versão mais antiga que tem no site é a 1.9.17 de 1997.

A versão mais recente que tem no site é a 4.24.9 de 01/12/2026.

---
