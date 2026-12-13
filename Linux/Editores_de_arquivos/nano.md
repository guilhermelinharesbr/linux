# NANO


### Sumário
- [Definição](#definição)
- [Site oficial](#site-oficial)
- [Pacote de instalação](#pacote-de-instalação)
- [Comandos](#comandos)
    - [nano](#nano-1)
    - [nano nome_arquivo](#nano-nome_arquivo)
    - [nano --version](#nano---version)
- [COMANDOS com CTRL](#comandos-com-ctrl)
    - [CTRL + g](#ctrl--g)
    - [CTRL + x](#ctrl--x)
    - [CTRL + o](#ctrl--o)
    - [CTRL + s](#ctrl--s)
    - [CTRL + k](#ctrl--k)
    - [CTRL + u](#ctrl--u)
    - [CTRL + w](#ctrl--w)
    - [CTRL + c](#ctrl--c)
    - [CTRL + a](#ctrl--a)
    - [CTRL + e](#ctrl--e)
    - [CTRL + y](#ctrl--y)
    - [CTRL + v](#ctrl--v)
    - [CTRL + símbolo ( / ) barra + Nº da linha](#ctrl--símbolo--barra--nº-da-linha)
    - [CTRL + símbolo ( _ ) underline + Nº da linha](#ctrl--símbolo-_-underline--nº-da-linha)
- [COMANDOS com ALT](#comandos-com-alt)
    - [ALT + símbolo ( \ ) barra invertida](#alt--símbolo--barra-invertida)
    - [ALT + símbolo ( / ) barra](#alt--símbolo----barra)
    - [ALT + u](#alt--u)
    - [ALT + e](#alt--e)


---

#### Definição

É um editor que deve ser executado a partir de um terminal, e se concentra em simplicidade. Nano é um _clone_ do antigo editor de texto **Pico**, o editor para o cliente de e-mail Pine, que foi muito popular lá pelos anos 90, em UNIX e sistemas do tipo UNIX. O Pine foi substituído pelo Alpine e o Pico pelo Nano, mas algumas coisas não mudaram - assim como a simplicidade de edição com o Nano. Lançado como software livre por Chris Allegretta em 1999.

Ao entrar no Nano ele abre um Menu na parte inferior da tela, onde aparece **^** interpretar como **Ctrl** e onde tiver **M-** interpretar como **Alt**. 
**^**  =  **Ctrl**
**M-** = **Alt**


---

#### Site Oficial

- [nano.org](https://www.nano-editor.org/)

---

#### Pacote de instalação

Derivados do Debian:
```bash
apt install nano
```

Derivados do Red Hat:
```bash
dnf install nano
ou
yum install nano
```

---

### Comandos

---

#### nano

Entra no editor. Já entra em modo de edição.

---

#### nano nome_arquivo

Entra no editor e já coloca um nome no arquivo, ou então edita um arquivo já existente. Já entra em modo de edição.

---

#### nano --version

Exibe a versão do editor.

---

### COMANDOS com CTRL

---

#### CTRL + g

Entra no menu de ajuda.

---

#### CTRL + x

Sai do editor e pergunta se deseja salvar o arquivo,  **y** para salvar e **n** para sair sem salvar, ou **Ctrl+c** para cancelar a saída do arquivo.

---

#### CTRL + o

Salva o arquivo. Muito usado para salvar um arquivo de cópia. Como se fosse o Save as no Libre Office.

---

#### CTRL + s

Salva o arquivo e permite ao usuário continuar trabalhando no arquivo.

---

#### CTRL + k

Recorta o texto selecionado.

---

#### CTRL + u

Cola o texto.

---

#### CTRL + w

Faz uma busca no texto.
A letra _w_ vem de _where_.

---

#### CTRL + c

Mostra a posição atual do cursor. 

Ex: [ line 13/100 (13%), col 8/94 (8%), char 93/5020 (1%) ]. 

Porém se estiver dentro de outro comando ele serve para cancelar a operação, 

Ex: Ctrl+c após o Ctrl+x cancela a saída do arquivo.

---

#### CTRL + a

Leva o cursor para o _início_ da linha. A tecla _Home_ faz a mesma coisa.

---

#### CTRL + e

Leva o cursor para o _fim_ da linha. A tecla _End_ faz a mesma coisa.

---

#### CTRL + y

Leva o cursor para a linha mais acima.  A tecla _Page Up_ faz a mesma coisa.

---

#### CTRL + v

Leva o cursor para a linha mais abaixo. A tecla _Page Down_ faz a mesma coisa.

---

#### CTRL + símbolo ( / ) barra + Nº da linha

Leva o cursor para a linha escolhida. 
Ex: Ao digitar só 9, ele vai para linha 9, mas se digitar 9,7 ele vai para linha 9 e para a coluna(caractere) 7, espaços em branco contam.

---

#### CTRL + símbolo ( _ ) underline + Nº da linha

Faz o mesmo que Ctrl+/.

---

### COMANDOS com ALT

---

#### ALT + símbolo ( \\ ) barra invertida

Leva o cursor para a primeira coluna e primeira linha do arquivo.

---

#### ALT + símbolo ( / ) barra

Leva o cursor para a linha após a última.

---

#### ALT + u

Desfaz a última alteração independente da linha. Ao continuar usando o **Alt+u** ele vai desfazendo cada alteração até não sobrar nenhuma.

---

#### ALT + e

Refaz as alterações. É o inverso do **Alt+u**.

---