Anotações e utilitários para montagem do ambiente para FTSL 2013.

# instalacao a partir dos pacotes locais
* precisa adicionar o repositorios e executar o apt-get update para que os pacotes sejam conhecidos
* aceitar a instalação de pacotes que não foram autenticados
* o cd de instalacao do debian deve estar montado

# repositorios
<pre>
deb http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg main
deb http://ftp.br.debian.org/debian/ wheezy main non-free contrib
deb ftp://ftp.pucpr.br/debian wheezy main non-free contrib
~                                                                               
~                                                                               
~                                                                               
/etc/apt/sources.list.d/pgdg.list
</pre>

# shp2pgsql-gui
* mudar nome da tabela de destino do shape AEROPORTOS_INTERNACIONAL para aeroportos
* Todos SRID 4326
* atentar que nessa versão do aplicativo, nomeia a coluna como geom (ao invés de the_geom na versão 1.5)
* Rodovias codificação UTF-8
* Brasil e aeroportos codificação LATIN1

# distancias geom * 100
* multiplicar por 100 as distâncias que não tem cast para geography 

# opengeo agora é boundlessgeo
* atualizar os links

# mouse scroll vm
* desabilitar mouse integration quando estiver executando e o CTRL direito libera o mouse

# Abilitar PAE
* Para a mensagem: virtual box PAE mode which is currently disabled by default in VirtualBox. PAE support can be enabled using the VM settings 
* Guest settings -> System -> Processor -> enable PAE/NX [nao está em (General/Advanced)] 
* https://forums.virtualbox.org/viewtopic.php?f=3&t=55791

# senhas vm
* ogis ogis
* root coelhotopetudo

# diretorio apt-cache (precisa root)
/var/cache/apt/archives

# pacotes debian copia
* keryx
* http://channikhabra.blogspot.com.br/2011/07/keryx-tutorial-download-software-for.html
* no downloader apagar a lista de repositórios para que funcione

# postgres tentativa
executei o script https://wiki.postgresql.org/wiki/Apt
usando o sh apt...
mas n consegui instalar o postgres

# postgis instalacao com pg91
http://blog.light42.com/wordpress/?p=1217
diz q instalou o pgis no pg91, mas n consegui executar

# instalacao ssl-cert
para instalar o ssl-cert talvez tenha que adicionar um repositorio "non-free"
http://unix.stackexchange.com/questions/76305/install-postgresql-9-2-on-debian-wheezy-on-virtualbox

# postgis compilar 
http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS20Debian70src

# debian dicas para configurar o debian 7
http://www.server-world.info/en/note?os=Debian_7.0&p=initial_conf&f=1

# postgis template configurar
caminho correto para os arquivos .sql do postgis
/usr/share/postgresql/9.2/contrib/postgis-2.1



# postgis correta intalacao pgis
<pre>
postgresql-9.2-pgmp - arbitrary precision integers and rationals for PostgreSQL 9.2
postgresql-9.2-pgpool2 - connection pool server and replication proxy for PostgreSQL - modules
postgresql-9.2-pgq3 - Skype tools for PostgreSQL replication, londiste and PGQ
postgresql-9.2-pgstatplans - pg_stat_plans is a variant of the standard Postgres contrib module
postgresql-9.2-pllua - Lua procedural language for PostgreSQL 9.2
postgresql-9.2-plproxy - database partitioning system for PostgreSQL 9.2
postgresql-9.2-plr - Procedural language interface between PostgreSQL and R
postgresql-9.2-plsh - PL/sh procedural language for PostgreSQL 9.2
postgresql-9.2-plv8 - Procedural language interface between PostgreSQL and JavaScript
postgresql-9.2-postgis-2.0 - Geographic objects support for PostgreSQL 9.2
postgresql-9.2-postgis-2.0-scripts - Geographic objects support for PostgreSQL 9.2 -- scripts
postgresql-9.2-postgis-2.1 - Geographic objects support for PostgreSQL 9.2
postgresql-9.2-postgis-2.1-scripts - Geographic objects support for PostgreSQL 9.2 -- scripts
postgresql-9.2-repmgr - replication manager support modules for PostgreSQL 9.2
postgresql-9.2-slony1-2 - replication system for PostgreSQL: PostgreSQL 9.2 server plug-in
postgresql-client-9.2 - front-end programs for PostgreSQL 9.2
postgresql-contrib-9.2 - additional facilities for PostgreSQL
root@ogisftsl:/tmp# apt-get install postgresql-9.2-postgis-2.1
Lendo listas de pacotes... Pronto
Construindo árvore de dependências       
Lendo informação de estado... Pronto
Os pacotes extra a seguir serão instalados:
  libarmadillo3 libblas3 libdap11 libdapclient3 libdapserver7 libepsilon0
  libfreexl1 libgdal1 libgeos-3.3.3 libgeos-c1 libgfortran3 libgif4
  libhdf4-0-alt libhdf5-7 libkml0 liblapack3 liblwgeom-2.1.0 libmysqlclient18
  libnetcdfc7 libodbc1 libogdi3.2 libpq5 libproj0 libquadmath0 libspatialite3
  liburiparser1 libxerces-c28 mysql-common odbcinst odbcinst1debian2
  pgdg-keyring postgis postgresql-9.2 postgresql-9.2-postgis-2.1-scripts
  postgresql-client-9.2 postgresql-client-common postgresql-common proj-bin
  proj-data ssl-cert
Pacotes sugeridos:
  libhdf4-doc libhdf4-alt-dev hdf4-tools libnetcdf4 libmyodbc odbc-postgresql
  tdsodbc unixodbc-bin ogdi-bin postgresql-9.3-postgis-2.1 oidentd
  ident-server locales-all postgresql-doc-9.2 proj-ps-doc openssl-blacklist
Os NOVOS pacotes a seguir serão instalados:
  libarmadillo3 libblas3 libdap11 libdapclient3 libdapserver7 libepsilon0
  libfreexl1 libgdal1 libgeos-3.3.3 libgeos-c1 libgfortran3 libgif4
  libhdf4-0-alt libhdf5-7 libkml0 liblapack3 liblwgeom-2.1.0 libmysqlclient18
  libnetcdfc7 libodbc1 libogdi3.2 libpq5 libproj0 libquadmath0 libspatialite3
  liburiparser1 libxerces-c28 mysql-common odbcinst odbcinst1debian2
  pgdg-keyring postgis postgresql-9.2 postgresql-9.2-postgis-2.1
  postgresql-9.2-postgis-2.1-scripts postgresql-client-9.2
  postgresql-client-common postgresql-common proj-bin proj-data ssl-cert
0 pacotes atualizados, 41 pacotes novos instalados, 0 a serem removidos e 0 não atualizados.
É preciso baixar 30,2 MB/30,4 MB de arquivos.
Depois desta operação, 113 MB adicionais de espaço em disco serão usados.
Você quer continuar [S/n]? 
Obter:1 http://ftp.de.debian.org/debian/ wheezy/main libdap11 i386 3.11.1-11 [420 kB]
Obter:2 http://ftp.de.debian.org/debian/ wheezy/main libdapclient3 i386 3.11.1-11 [161 kB]
Obter:3 http://ftp.de.debian.org/debian/ wheezy/main libdapserver7 i386 3.11.1-11 [99,6 kB]
Obter:4 http://ftp.de.debian.org/debian/ wheezy/main libgfortran3 i386 4.7.2-5 [335 kB]
Obter:5 http://ftp.de.debian.org/debian/ wheezy/main mysql-common all 5.5.31+dfsg-0+wheezy1 [85,3 kB]
Obter:6 http://ftp.de.debian.org/debian/ wheezy/main libmysqlclient18 i386 5.5.31+dfsg-0+wheezy1 [671 kB]
Obter:7 http://ftp.de.debian.org/debian/ wheezy/main libodbc1 i386 2.2.14p2-5 [252 kB]
Obter:8 http://ftp.de.debian.org/debian/ wheezy/main odbcinst i386 2.2.14p2-5 [40,5 kB]
Obter:9 http://ftp.de.debian.org/debian/ wheezy/main odbcinst1debian2 i386 2.2.14p2-5 [78,8 kB]
Obter:10 http://ftp.de.debian.org/debian/ wheezy/main libfreexl1 i386 1.0.0b-1 [22,0 kB]
Obter:11 http://ftp.de.debian.org/debian/ wheezy/main libblas3 i386 1.2.20110419-5 [213 kB]
Obter:12 http://ftp.de.debian.org/debian/ wheezy/main liblapack3 i386 3.4.1+dfsg-1+deb70u1 [3.294 kB]
Obter:13 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main liblwgeom-2.1.0 i386 2.1.0-2.pgdg70+1 [269 kB]
Obter:14 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main libpq5 i386 9.3.0-2.pgdg70+1 [549 kB]
Obter:15 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main pgdg-keyring all 2012.1 [4.102 B]
Obter:16 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main postgis i386 2.1.0-2.pgdg70+1 [324 kB]
Obter:17 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main postgresql-client-common all 149.pgdg70+1 [70,3 kB]
Obter:18 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main postgresql-client-9.2 i386 9.2.4-2.pgdg70+1 [1.382 kB]
Obter:19 http://ftp.de.debian.org/debian/ wheezy/main libarmadillo3 i386 1:3.2.3+dfsg-1 [19,0 kB]
Obter:20 http://ftp.de.debian.org/debian/ wheezy/main libgeos-3.3.3 i386 3.3.3-1.1 [674 kB]
Obter:21 http://ftp.de.debian.org/debian/ wheezy/main libgeos-c1 i386 3.3.3-1.1 [174 kB]
Obter:22 http://ftp.de.debian.org/debian/ wheezy/main libgif4 i386 4.1.6-10 [42,6 kB]
Obter:23 http://ftp.de.debian.org/debian/ wheezy/main libhdf5-7 i386 1.8.8-9 [1.331 kB]
Obter:24 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main postgresql-common all 149.pgdg70+1 [157 kB]
Obter:25 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main postgresql-9.2 i386 9.2.4-2.pgdg70+1 [3.771 kB]
Obter:26 http://ftp.de.debian.org/debian/ wheezy/main proj-data i386 4.7.0-2 [2.935 kB]
Obter:27 http://ftp.de.debian.org/debian/ wheezy/main libproj0 i386 4.7.0-2 [132 kB]
Obter:28 http://ftp.de.debian.org/debian/ wheezy/main libnetcdfc7 i386 1:4.1.3-6+b1 [365 kB]
Obter:29 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main postgresql-9.2-postgis-2.1-scripts all 2.1.0-2.pgdg70+1 [3.254 kB]
Obter:30 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main postgresql-9.2-postgis-2.1 i386 2.1.0-2.pgdg70+1 [388 kB]
Obter:31 http://ftp.de.debian.org/debian/ wheezy/main liburiparser1 i386 0.7.5-1 [44,1 kB]
Obter:32 http://ftp.de.debian.org/debian/ wheezy/main libxerces-c28 i386 2.8.0+deb1-3 [1.395 kB]
Obter:33 http://ftp.de.debian.org/debian/ wheezy/main libepsilon0 i386 0.9.1-2 [45,3 kB]
Obter:34 http://ftp.de.debian.org/debian/ wheezy/main libhdf4-0-alt i386 4.2r4-13 [297 kB]
Obter:35 http://ftp.de.debian.org/debian/ wheezy/main libkml0 i386 1.3.0~r863-4.1 [846 kB]
Obter:36 http://ftp.de.debian.org/debian/ wheezy/main libogdi3.2 i386 3.2.0~beta2-7 [274 kB]
Obter:37 http://ftp.de.debian.org/debian/ wheezy/main libspatialite3 i386 3.0.0~beta20110817-3+deb7u1 [860 kB]
Obter:38 http://ftp.de.debian.org/debian/ wheezy/main libgdal1 i386 1.9.0-3.1 [4.842 kB]
Obter:39 http://ftp.de.debian.org/debian/ wheezy/main ssl-cert all 1.0.32 [19,5 kB]
Obter:40 http://ftp.de.debian.org/debian/ wheezy/main proj-bin i386 4.7.0-2 [57,4 kB]
Baixados 30,1 MB em 10min 23s (48,4 kB/s)                                      
Falhou ao buscar http://ftp.de.debian.org/debian/pool/main/u/uriparser/liburiparser1_0.7.5-1_i386.deb  Tamanho incorreto
E: Impossível buscar alguns arquivos, talvez executar apt-get update ou tentar com --fix-missing?
root@ogisftsl:/tmp# apt-get install postgresql-9.2-postgis-2.1 --fix-missing
Lendo listas de pacotes... Pronto
Construindo árvore de dependências       
Lendo informação de estado... Pronto
Os pacotes extra a seguir serão instalados:
  libarmadillo3 libblas3 libdap11 libdapclient3 libdapserver7 libepsilon0
  libfreexl1 libgdal1 libgeos-3.3.3 libgeos-c1 libgfortran3 libgif4
  libhdf4-0-alt libhdf5-7 libkml0 liblapack3 liblwgeom-2.1.0 libmysqlclient18
  libnetcdfc7 libodbc1 libogdi3.2 libpq5 libproj0 libquadmath0 libspatialite3
  liburiparser1 libxerces-c28 mysql-common odbcinst odbcinst1debian2
  pgdg-keyring postgis postgresql-9.2 postgresql-9.2-postgis-2.1-scripts
  postgresql-client-9.2 postgresql-client-common postgresql-common proj-bin
  proj-data ssl-cert
Pacotes sugeridos:
  libhdf4-doc libhdf4-alt-dev hdf4-tools libnetcdf4 libmyodbc odbc-postgresql
  tdsodbc unixodbc-bin ogdi-bin postgresql-9.3-postgis-2.1 oidentd
  ident-server locales-all postgresql-doc-9.2 proj-ps-doc openssl-blacklist
Os NOVOS pacotes a seguir serão instalados:
  libarmadillo3 libblas3 libdap11 libdapclient3 libdapserver7 libepsilon0
  libfreexl1 libgdal1 libgeos-3.3.3 libgeos-c1 libgfortran3 libgif4
  libhdf4-0-alt libhdf5-7 libkml0 liblapack3 liblwgeom-2.1.0 libmysqlclient18
  libnetcdfc7 libodbc1 libogdi3.2 libpq5 libproj0 libquadmath0 libspatialite3
  liburiparser1 libxerces-c28 mysql-common odbcinst odbcinst1debian2
  pgdg-keyring postgis postgresql-9.2 postgresql-9.2-postgis-2.1
  postgresql-9.2-postgis-2.1-scripts postgresql-client-9.2
  postgresql-client-common postgresql-common proj-bin proj-data ssl-cert
0 pacotes atualizados, 41 pacotes novos instalados, 0 a serem removidos e 0 não atualizados.
É preciso baixar 44,1 kB/30,4 MB de arquivos.
Depois desta operação, 113 MB adicionais de espaço em disco serão usados.
Você quer continuar [S/n]? 
Obter:1 http://ftp.de.debian.org/debian/ wheezy/main liburiparser1 i386 0.7.5-1 [44,1 kB]
Baixados 44,1 kB em 2s (19,8 kB/s)     
Extraíndo templates de pacotes : 100%
Pré-configurando pacotes ...
A seleccionar pacote anteriormente não seleccionado libdap11:i386.
(Lendo banco de dados ... 80104 ficheiros e directórios actualmente instalados.)
Desempacotando libdap11:i386 (de .../libdap11_3.11.1-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libdapclient3:i386.
Desempacotando libdapclient3:i386 (de .../libdapclient3_3.11.1-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libdapserver7:i386.
Desempacotando libdapserver7:i386 (de .../libdapserver7_3.11.1-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libquadmath0:i386.
Desempacotando libquadmath0:i386 (de .../libquadmath0_4.7.2-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libgfortran3:i386.
Desempacotando libgfortran3:i386 (de .../libgfortran3_4.7.2-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado mysql-common.
Desempacotando mysql-common (de .../mysql-common_5.5.31+dfsg-0+wheezy1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado libmysqlclient18:i386.
Desempacotando libmysqlclient18:i386 (de .../libmysqlclient18_5.5.31+dfsg-0+wheezy1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libodbc1:i386.
Desempacotando libodbc1:i386 (de .../libodbc1_2.2.14p2-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado odbcinst.
Desempacotando odbcinst (de .../odbcinst_2.2.14p2-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado odbcinst1debian2:i386.
Desempacotando odbcinst1debian2:i386 (de .../odbcinst1debian2_2.2.14p2-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libfreexl1:i386.
Desempacotando libfreexl1:i386 (de .../libfreexl1_1.0.0b-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libblas3.
Desempacotando libblas3 (de .../libblas3_1.2.20110419-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado liblapack3.
Desempacotando liblapack3 (de .../liblapack3_3.4.1+dfsg-1+deb70u1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libarmadillo3.
Desempacotando libarmadillo3 (de .../libarmadillo3_1%3a3.2.3+dfsg-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libgeos-3.3.3.
Desempacotando libgeos-3.3.3 (de .../libgeos-3.3.3_3.3.3-1.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libgeos-c1.
Desempacotando libgeos-c1 (de .../libgeos-c1_3.3.3-1.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libgif4.
Desempacotando libgif4 (de .../libgif4_4.1.6-10_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libhdf5-7.
Desempacotando libhdf5-7 (de .../libhdf5-7_1.8.8-9_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado proj-data.
Desempacotando proj-data (de .../proj-data_4.7.0-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libproj0.
Desempacotando libproj0 (de .../libproj0_4.7.0-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado liblwgeom-2.1.0.
Desempacotando liblwgeom-2.1.0 (de .../liblwgeom-2.1.0_2.1.0-2.pgdg70+1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libnetcdfc7.
Desempacotando libnetcdfc7 (de .../libnetcdfc7_1%3a4.1.3-6+b1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libpq5.
Desempacotando libpq5 (de .../libpq5_9.3.0-2.pgdg70+1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado liburiparser1.
Desempacotando liburiparser1 (de .../liburiparser1_0.7.5-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libxerces-c28.
Desempacotando libxerces-c28 (de .../libxerces-c28_2.8.0+deb1-3_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado pgdg-keyring.
Desempacotando pgdg-keyring (de .../pgdg-keyring_2012.1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado libepsilon0.
Desempacotando libepsilon0 (de .../libepsilon0_0.9.1-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libhdf4-0-alt.
Desempacotando libhdf4-0-alt (de .../libhdf4-0-alt_4.2r4-13_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libkml0.
Desempacotando libkml0 (de .../libkml0_1.3.0~r863-4.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libogdi3.2.
Desempacotando libogdi3.2 (de .../libogdi3.2_3.2.0~beta2-7_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libspatialite3.
Desempacotando libspatialite3 (de .../libspatialite3_3.0.0~beta20110817-3+deb7u1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libgdal1.
Desempacotando libgdal1 (de .../libgdal1_1.9.0-3.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado postgis.
Desempacotando postgis (de .../postgis_2.1.0-2.pgdg70+1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado postgresql-client-common.
Desempacotando postgresql-client-common (de .../postgresql-client-common_149.pgdg70+1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado postgresql-client-9.2.
Desempacotando postgresql-client-9.2 (de .../postgresql-client-9.2_9.2.4-2.pgdg70+1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado ssl-cert.
Desempacotando ssl-cert (de .../ssl-cert_1.0.32_all.deb) ...
A seleccionar pacote anteriormente não seleccionado postgresql-common.
Desempacotando postgresql-common (de .../postgresql-common_149.pgdg70+1_all.deb) ...
A acrescentar 'desvio de /usr/bin/pg_config para /usr/bin/pg_config.libpq-dev por postgresql-common'
A seleccionar pacote anteriormente não seleccionado postgresql-9.2.
Desempacotando postgresql-9.2 (de .../postgresql-9.2_9.2.4-2.pgdg70+1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado postgresql-9.2-postgis-2.1-scripts.
Desempacotando postgresql-9.2-postgis-2.1-scripts (de .../postgresql-9.2-postgis-2.1-scripts_2.1.0-2.pgdg70+1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado postgresql-9.2-postgis-2.1.
Desempacotando postgresql-9.2-postgis-2.1 (de .../postgresql-9.2-postgis-2.1_2.1.0-2.pgdg70+1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado proj-bin.
Desempacotando proj-bin (de .../proj-bin_4.7.0-2_i386.deb) ...
Processando gatilhos para man-db ...
Configurando libdap11:i386 (3.11.1-11) ...
Configurando libdapclient3:i386 (3.11.1-11) ...
Configurando libdapserver7:i386 (3.11.1-11) ...
Configurando libquadmath0:i386 (4.7.2-5) ...
Configurando libgfortran3:i386 (4.7.2-5) ...
Configurando mysql-common (5.5.31+dfsg-0+wheezy1) ...
Configurando libmysqlclient18:i386 (5.5.31+dfsg-0+wheezy1) ...
Configurando libodbc1:i386 (2.2.14p2-5) ...
Configurando libfreexl1:i386 (1.0.0b-1) ...
Configurando libblas3 (1.2.20110419-5) ...
update-alternatives: a usar /usr/lib/libblas/libblas.so.3 para disponibilizar /usr/lib/libblas.so.3 (libblas.so.3) em modo automático
Configurando liblapack3 (3.4.1+dfsg-1+deb70u1) ...
update-alternatives: a usar /usr/lib/lapack/liblapack.so.3 para disponibilizar /usr/lib/liblapack.so.3 (liblapack.so.3) em modo automático
Configurando libarmadillo3 (1:3.2.3+dfsg-1) ...
Configurando libgeos-3.3.3 (3.3.3-1.1) ...
Configurando libgeos-c1 (3.3.3-1.1) ...
Configurando libgif4 (4.1.6-10) ...
Configurando libhdf5-7 (1.8.8-9) ...
Configurando proj-data (4.7.0-2) ...
Configurando libproj0 (4.7.0-2) ...
Configurando liblwgeom-2.1.0 (2.1.0-2.pgdg70+1) ...
Configurando libnetcdfc7 (1:4.1.3-6+b1) ...
Configurando libpq5 (9.3.0-2.pgdg70+1) ...
Configurando liburiparser1 (0.7.5-1) ...
Configurando libxerces-c28 (2.8.0+deb1-3) ...
Configurando pgdg-keyring (2012.1) ...

Arquivo de configuração '/etc/apt/trusted.gpg.d/apt.postgresql.org.gpg'
 ==> Arquivo no sistema criado por você ou por um script.
 ==> Arquivo também no pacote, fornecido pelo mantenedor dele.
   O que deseja fazer? As suas opções são:
    Y ou I  : instalar a versão do pacote do maintainer
    N ou O  : manter a versão actualmente instalada
      D     : mostrar diferenças entre as versões
      Z     : iniciar uma shell para examinar a situação
 A ação padrão é manter sua versão atual.
*** apt.postgresql.org.gpg (Y/I/N/O/D/Z) [padrão=N] ? y
Instalando nova versão do arquivo de configuração /etc/apt/trusted.gpg.d/apt.postgresql.org.gpg ...
Configurando libepsilon0 (0.9.1-2) ...
Configurando libhdf4-0-alt (4.2r4-13) ...
Configurando libkml0 (1.3.0~r863-4.1) ...
Configurando libogdi3.2 (3.2.0~beta2-7) ...
Configurando libspatialite3 (3.0.0~beta20110817-3+deb7u1) ...
Configurando postgresql-client-common (149.pgdg70+1) ...
Configurando postgresql-client-9.2 (9.2.4-2.pgdg70+1) ...
update-alternatives: a usar /usr/share/postgresql/9.2/man/man1/psql.1.gz para disponibilizar /usr/share/man/man1/psql.1.gz (psql.1.gz) em modo automático
Configurando ssl-cert (1.0.32) ...
Configurando postgresql-common (149.pgdg70+1) ...
Adicionando usuário postgres ao grupo ssl-cert
Building PostgreSQL dictionaries from installed myspell/hunspell packages...
Removing obsolete dictionary files:
[warn] No PostgreSQL clusters exist; see "man pg_createcluster" ... (warning).
Configurando postgresql-9.2 (9.2.4-2.pgdg70+1) ...
Creating new cluster 9.2/main ...
  config /etc/postgresql/9.2/main
  data   /var/lib/postgresql/9.2/main
  locale pt_BR.UTF-8
  port   5432
update-alternatives: a usar /usr/share/postgresql/9.2/man/man1/postmaster.1.gz para disponibilizar /usr/share/man/man1/postmaster.1.gz (postmaster.1.gz) em modo automático
[ ok ] Starting PostgreSQL 9.2 database server: main.
Configurando postgresql-9.2-postgis-2.1-scripts (2.1.0-2.pgdg70+1) ...
Configurando proj-bin (4.7.0-2) ...
Configurando odbcinst1debian2:i386 (2.2.14p2-5) ...
Configurando libgdal1 (1.9.0-3.1) ...
Configurando postgis (2.1.0-2.pgdg70+1) ...
Configurando postgresql-9.2-postgis-2.1 (2.1.0-2.pgdg70+1) ...
Configurando odbcinst (2.2.14p2-5) ...
</pre>

# pgadmin3 instalacao
<pre>
root@ogisftsl:/tmp# apt-cache search pgadmin
postgresql-contrib-8.2 - additional facilities for PostgreSQL
postgresql-contrib-8.3 - additional facilities for PostgreSQL
postgresql-contrib-8.4 - additional facilities for PostgreSQL
postgresql-contrib-9.0 - additional facilities for PostgreSQL
postgresql-contrib-9.2 - additional facilities for PostgreSQL
postgresql-contrib-9.3 - additional facilities for PostgreSQL
pgadmin3-data - graphical administration tool for PostgreSQL - documentation
pgadmin3-dbg - graphical administration tool for PostgreSQL (debugging symbols)
pgagent - job scheduler for PostgreSQL
phppgadmin - web-based administration tool for PostgreSQL
postgresql-contrib-9.1 - additional facilities for PostgreSQL
pgadmin3 - ferramenta gráfica de administração para PostgreSQL
root@ogisftsl:/tmp# apt-get install pgadmin3
Lendo listas de pacotes... Pronto
Construindo árvore de dependências       
Lendo informação de estado... Pronto
Os pacotes extra a seguir serão instalados:
  libwxbase2.8-0 libwxgtk2.8-0 pgadmin3-data pgagent
Pacotes sugeridos:
  libgnomeprintui2.2-0 postgresql-contrib
Os NOVOS pacotes a seguir serão instalados:
  libwxbase2.8-0 libwxgtk2.8-0 pgadmin3 pgadmin3-data pgagent
0 pacotes atualizados, 5 pacotes novos instalados, 0 a serem removidos e 0 não atualizados.
É preciso baixar 12,5 MB de arquivos.
Depois desta operação, 30,6 MB adicionais de espaço em disco serão usados.
Você quer continuar [S/n]? 
Obter:1 http://ftp.de.debian.org/debian/ wheezy/main libwxbase2.8-0 i386 2.8.12.1-12 [701 kB]
Obter:2 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main pgadmin3-data all 1.18.0-1.pgdg70+1 [5.427 kB]
Obter:3 http://ftp.de.debian.org/debian/ wheezy/main libwxgtk2.8-0 i386 2.8.12.1-12 [3.462 kB]
Obter:4 http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg/main pgadmin3 i386 1.18.0-1.pgdg70+1 [2.882 kB]
Obter:5 http://ftp.de.debian.org/debian/ wheezy/main pgagent i386 3.2.1-1 [39,0 kB]
Baixados 12,5 MB em 3min 4s (67,9 kB/s)                                        
A seleccionar pacote anteriormente não seleccionado libwxbase2.8-0:i386.
(Lendo banco de dados ... 81118 ficheiros e directórios actualmente instalados.)
Desempacotando libwxbase2.8-0:i386 (de .../libwxbase2.8-0_2.8.12.1-12_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libwxgtk2.8-0:i386.
Desempacotando libwxgtk2.8-0:i386 (de .../libwxgtk2.8-0_2.8.12.1-12_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado pgadmin3-data.
Desempacotando pgadmin3-data (de .../pgadmin3-data_1.18.0-1.pgdg70+1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado pgadmin3.
Desempacotando pgadmin3 (de .../pgadmin3_1.18.0-1.pgdg70+1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado pgagent.
Desempacotando pgagent (de .../pgagent_3.2.1-1_i386.deb) ...
Processando gatilhos para desktop-file-utils ...
Processando gatilhos para gnome-menus ...
Processando gatilhos para man-db ...
Processando gatilhos para menu ...
Configurando libwxbase2.8-0:i386 (2.8.12.1-12) ...
Configurando libwxgtk2.8-0:i386 (2.8.12.1-12) ...
Configurando pgadmin3-data (1.18.0-1.pgdg70+1) ...
Configurando pgadmin3 (1.18.0-1.pgdg70+1) ...
Configurando pgagent (3.2.1-1) ...
Processando gatilhos para menu ...
</pre>

# 020 configurando o banco
<pre>
root@ogisftsl:/tmp# su postgres
postgres@ogisftsl:/tmp$ createuser -P -s sa_gis
Digite a senha para a nova role: 
Digite-a novamente: 
postgres@ogisftsl:/tmp$ createdb -O sa_gis template_postgis
postgres@ogisftsl:/tmp$ cd /usr/share/
postgres@ogisftsl:/usr/share$ ls
aclocal			   gjs-1.0			   nano
acpi-support		   glib-2.0			   nautilus
adduser			   gnome			   nfs-common
alsa			   gnome-background-properties	   nm-applet
antler			   gnome-bluetooth		   omf
app-install		   gnome-control-center		   os-prober
applications		   gnome-dictionary		   PackageKit
apport			   gnome-js			   pam
apps			   gnome-packagekit		   pam-configs
aptitude		   gnome-panel			   perl
apt-listchanges		   gnome-power-manager		   perl5
apt-xapian-index	   gnome-screenshot		   pgadmin3
aspell			   gnome-session		   pixmaps
avahi			   gnome-settings-daemon	   pkgconfig
backgrounds		   gnome-shell			   plymouth
baobab			   gnome-system-log		   polkit-1
base-files		   gnome-system-monitor		   poppler
base-passwd		   gnome-terminal		   popularity-contest
bash-completion		   gnome-user-share		   postgresql
binfmts			   gnupg			   postgresql-common
brasero			   groff			   ppp
bsd-mailx		   grub				   proj
bug			   gst-plugins-base		   pulseaudio
ca-certificates		   gstreamer-0.10		   pyshared
calendar		   gtk-doc			   python
caribou			   gtk-engines			   python-apt
cheese			   gtksourceview-3.0		   python-support
color			   gvfs				   readline
common-licenses		   hal				   reportbug
consolefonts		   help				   seed-gtk3
console-setup		   i18n				   sgml
consoletrans		   iceweasel			   sgml-base
dbus-1			   icons			   sounds
dconf-editor		   ImageMagick-6.7.7		   ssh
debconf			   images			   ssl-cert
debhelper		   info				   sushi
debianutils		   initramfs-tools		   sysvinit
desktop-base		   insserv			   sysv-rc
desktop-directories	   installation-report		   tabset
dict			   iptables			   tasksel
dictionaries-common	   java				   telepathy
directfb-1.2.10		   kde4				   terminfo
discover		   keyrings			   texinfo
djvu			   libc-bin			   texmf
doc			   libgnomekbd			   themes
doc-base		   libgphoto2			   thumbnailers
dpkg			   libgweather			   tools
emacs			   libnm-gtk			   tracker
empathy			   libquvi-scripts		   vim
enchant			   libsocialweb			   vino
eog			   libthai			   vte
evince			   libwacom			   w3m
evolution-data-server-3.4  lintian			   wallpapers
farstream		   locale			   webkitgtk-3.0
file			   man				   X11
fonts			   man-db			   xml
gcalctool		   menu				   xml-core
gconf			   metacity			   xserver-xorg
GConf			   mime				   xsessions
gcr-3			   misc				   xulrunner-10.0
gdal			   mobile-broadband-provider-info  yelp
gdict-1.0		   mousetweaks			   yelp-xsl
gdm			   mozilla			   zenity
GeoIP			   mutter			   zoneinfo
ghostscript		   mx
postgres@ogisftsl:/usr/share$ cd postgresql
postgres@ogisftsl:/usr/share/postgresql$ ls
9.2
postgres@ogisftsl:/usr/share/postgresql$ cd 9.2/
postgres@ogisftsl:/usr/share/postgresql/9.2$ ls
contrib			pg_service.conf.sample	snowball_create.sql
conversion_create.sql	postgres.bki		sql_features.txt
extension		postgres.description	system_views.sql
information_schema.sql	postgresql.conf.sample	timezonesets
man			postgres.shdescription	tsearch_data
pg_hba.conf.sample	psqlrc.sample
pg_ident.conf.sample	recovery.conf.sample
postgres@ogisftsl:/usr/share/postgresql/9.2$ cd contrib/
postgres@ogisftsl:/usr/share/postgresql/9.2/contrib$ ls
postgis-2.1
postgres@ogisftsl:/usr/share/postgresql/9.2/contrib$ cd postgis-2.1/
postgres@ogisftsl:/usr/share/postgresql/9.2/contrib/postgis-2.1$ ls
legacy_gist.sql		      rtpostgis_upgrade_20_21.sql
legacy_minimal.sql	      rtpostgis_upgrade_21_minor.sql
legacy.sql		      spatial_ref_sys.sql
postgis_comments.sql	      topology_comments.sql
postgis_restore.pl	      topology.sql
postgis.sql		      topology_upgrade_21_minor.sql
postgis_upgrade_20_21.sql     uninstall_legacy.sql
postgis_upgrade_21_minor.sql  uninstall_postgis.sql
raster_comments.sql	      uninstall_rtpostgis.sql
rtpostgis_legacy.sql	      uninstall_sfcgal.sql
rtpostgis.sql		      uninstall_topology.sql
postgres@ogisftsl:/usr/share/postgresql/9.2/contrib/postgis-2.1$ 
</pre>


# 030 qgis preparacao
<pre>
vi /etc/apt/sources.list.d/pgdg.list

deb     http://qgis.org/debian wheezy main
deb-src http://qgis.org/debian wheezy main
</pre>
# 035 qgis instalacao inst qgis
<pre>
sudo apt-get install qgis python-qgis qgis-plugin-grass
- # faltou texto aqui
  tcl-tclreadline
Os NOVOS pacotes a seguir serão instalados:
  blt fonts-lyx gdal-bin ghostscript grass-core gsfonts libaudio2
  libavdevice53 libavformat53 libcoin60 libglade2-0 libgraphicsmagick3
  libgsl0ldbl libiso9660-8 libmad0 libmng1 libopenscenegraph80
  libopenthreads14 libosgearth1 libpostproc52 libqgis2.0.1 libqscintilla2-8
  libqt4-dbus libqt4-declarative libqt4-designer libqt4-help libqt4-network
  libqt4-opengl libqt4-script libqt4-scripttools libqt4-sql libqt4-sql-mysql
  libqt4-svg libqt4-test libqt4-xml libqt4-xmlpatterns libqtassistantclient4
  libqtcore4 libqtdbus4 libqtgui4 libqtwebkit4 libqwt6 libspatialindex1
  libswscale2 libtiff5 libvcdinfo0 libwmf0.2-7 libxine1 libxine1-bin
  libxine1-ffmpeg libxine1-misc-plugins libxine1-plugins libxss1 libzip2
  python-cairo python-dateutil python-egenix-mxdatetime python-egenix-mxtools
  python-gdal python-glade2 python-gobject python-gobject-2 python-gtk2
  python-matplotlib python-matplotlib-data python-numpy python-psycopg2
  python-pyparsing python-qgis python-qgis-common python-qscintilla2
  python-qt4 python-sip python-tk python-tz qdbus qgis qgis-common
  qgis-plugin-globe qgis-plugin-globe-common qgis-plugin-grass
  qgis-plugin-grass-common qgis-providers qgis-providers-common tcl8.5 tk8.5
0 pacotes atualizados, 86 pacotes novos instalados, 0 a serem removidos e 0 não atualizados.
É preciso baixar 41,8 MB/130 MB de arquivos.
Depois desta operação, 383 MB adicionais de espaço em disco serão usados.
Você quer continuar [S/n]? 
AVISO: Os pacotes a seguir não podem ser autenticados!
  libqgis2.0.1 python-qgis-common python-qgis qgis-providers-common
  qgis-providers qgis-common qgis qgis-plugin-globe-common qgis-plugin-globe
  qgis-plugin-grass-common qgis-plugin-grass
Instalar estes pacotes sem verificação [s/N]? s
Obter:1 http://ftp.de.debian.org/debian/ wheezy/main libxss1 i386 1:1.2.2-1 [17,5 kB]
Obter:2 http://ftp.de.debian.org/debian/ wheezy/main libcoin60 i386 3.1.3-2.2 [3.144 kB]
Obter:3 http://ftp.de.debian.org/debian/ wheezy/main libglade2-0 i386 1:2.6.4-1 [87,2 kB]
Obter:4 http://ftp.de.debian.org/debian/ wheezy/main libgraphicsmagick3 i386 1.3.16-1.1 [1.296 kB]
Obter:5 http://ftp.de.debian.org/debian/ wheezy/main libgsl0ldbl i386 1.15+dfsg.2-2 [1.022 kB]
Obter:6 http://ftp.de.debian.org/debian/ wheezy/main libiso9660-8 i386 0.83-4 [138 kB]
Obter:7 http://ftp.de.debian.org/debian/ wheezy/main libmad0 i386 0.15.1b-7 [80,0 kB]
Obter:8 http://ftp.de.debian.org/debian/ wheezy/main libopenthreads14 i386 3.0.1-4 [22,6 kB]
Obter:9 http://ftp.de.debian.org/debian/ wheezy/main libxine1-bin i386 1.1.21-1+b1 [1.663 kB]
Obter:10 http://ftp.de.debian.org/debian/ wheezy/main libxine1-ffmpeg i386 1.1.21-1+b1 [246 kB]
Obter:11 http://ftp.de.debian.org/debian/ wheezy/main libvcdinfo0 i386 0.7.24+dfsg-0.1 [137 kB]
Obter:12 http://ftp.de.debian.org/debian/ wheezy/main libxine1-misc-plugins i386 1.1.21-1+b1 [685 kB]
Obter:13 http://ftp.de.debian.org/debian/ wheezy/main libxine1-plugins all 1.1.21-1 [64,7 kB]
Obter:14 http://ftp.de.debian.org/debian/ wheezy/main libxine1 i386 1.1.21-1+b1 [1.572 B]
Obter:15 http://ftp.de.debian.org/debian/ wheezy/main libopenscenegraph80 i386 3.0.1-4 [8.778 kB]
Obter:16 http://ftp.de.debian.org/debian/ wheezy/main libqscintilla2-8 i386 2.6.2-2 [1.142 kB]
44% [16 libqscintilla2-8 809 kB/1.142 kB 71%]                45,9 kB/s 8min 34s^C
root@ogisftsl:/home/ogis# apt-get install qgis python-qgis qgis-plugin-grass --fix-missing
Lendo listas de pacotes... Pronto
Construindo árvore de dependências       
Lendo informação de estado... Pronto
Os pacotes extra a seguir serão instalados:
  blt fonts-lyx gdal-bin ghostscript grass-core gsfonts libaudio2
  libavdevice53 libavformat53 libcoin60 libglade2-0 libgraphicsmagick3
  libgsl0ldbl libiso9660-8 libmad0 libmng1 libopenscenegraph80
  libopenthreads14 libosgearth1 libpostproc52 libqgis2.0.1 libqscintilla2-8
  libqt4-dbus libqt4-declarative libqt4-designer libqt4-help libqt4-network
  libqt4-opengl libqt4-script libqt4-scripttools libqt4-sql libqt4-sql-mysql
  libqt4-svg libqt4-test libqt4-xml libqt4-xmlpatterns libqtassistantclient4
  libqtcore4 libqtdbus4 libqtgui4 libqtwebkit4 libqwt6 libspatialindex1
  libswscale2 libtiff5 libvcdinfo0 libwmf0.2-7 libxine1 libxine1-bin
  libxine1-ffmpeg libxine1-misc-plugins libxine1-plugins libxss1 libzip2
  python-cairo python-dateutil python-egenix-mxdatetime python-egenix-mxtools
  python-gdal python-glade2 python-gobject python-gobject-2 python-gtk2
  python-matplotlib python-matplotlib-data python-numpy python-psycopg2
  python-pyparsing python-qgis-common python-qscintilla2 python-qt4 python-sip
  python-tk python-tz qdbus qgis-common qgis-plugin-globe
  qgis-plugin-globe-common qgis-plugin-grass-common qgis-providers
  qgis-providers-common tcl8.5 tk8.5
Pacotes sugeridos:
  blt-demo ghostscript-cups ghostscript-x hpijs grass-doc grass-gui grass-dev
  e00compr avce00 gnuplot gpsbabel gpstrans netpbm python-rpy2 xml2 nas
  libsimage-dev libopenal0a graphicsmagick-dbg gsl-ref-psdoc gsl-doc-pdf
  gsl-doc-info gsl-ref-html openscenegraph libqt4-declarative-folderlistmodel
  libqt4-declarative-gestures libqt4-declarative-particles
  libqt4-declarative-shaders qt4-qmlviewer libqt4-dev qt4-qtconfig gxine
  xine-ui libxine1-doc libxine-doc libxine1-gnome python-egenix-mxdatetime-dbg
  python-egenix-mxdatetime-doc python-egenix-mxtools-dbg
  python-egenix-mxtools-doc python-gtk2-doc python-gobject-2-dbg dvipng
  ipython python-configobj python-excelerator python-matplotlib-doc
  python-scipy python-traits python-wxgtk2.8 texlive-extra-utils
  texlive-latex-extra python-numpy-doc python-numpy-dbg python-nose python-dev
  gfortran gcc python-psycopg2-doc python-qt4-dbg tix python-tk-dbg
  tcl-tclreadline
Os NOVOS pacotes a seguir serão instalados:
  blt fonts-lyx gdal-bin ghostscript grass-core gsfonts libaudio2
  libavdevice53 libavformat53 libcoin60 libglade2-0 libgraphicsmagick3
  libgsl0ldbl libiso9660-8 libmad0 libmng1 libopenscenegraph80
  libopenthreads14 libosgearth1 libpostproc52 libqgis2.0.1 libqscintilla2-8
  libqt4-dbus libqt4-declarative libqt4-designer libqt4-help libqt4-network
  libqt4-opengl libqt4-script libqt4-scripttools libqt4-sql libqt4-sql-mysql
  libqt4-svg libqt4-test libqt4-xml libqt4-xmlpatterns libqtassistantclient4
  libqtcore4 libqtdbus4 libqtgui4 libqtwebkit4 libqwt6 libspatialindex1
  libswscale2 libtiff5 libvcdinfo0 libwmf0.2-7 libxine1 libxine1-bin
  libxine1-ffmpeg libxine1-misc-plugins libxine1-plugins libxss1 libzip2
  python-cairo python-dateutil python-egenix-mxdatetime python-egenix-mxtools
  python-gdal python-glade2 python-gobject python-gobject-2 python-gtk2
  python-matplotlib python-matplotlib-data python-numpy python-psycopg2
  python-pyparsing python-qgis python-qgis-common python-qscintilla2
  python-qt4 python-sip python-tk python-tz qdbus qgis qgis-common
  qgis-plugin-globe qgis-plugin-globe-common qgis-plugin-grass
  qgis-plugin-grass-common qgis-providers qgis-providers-common tcl8.5 tk8.5
0 pacotes atualizados, 86 pacotes novos instalados, 0 a serem removidos e 0 não atualizados.
É preciso baixar 24,4 MB/130 MB de arquivos.
Depois desta operação, 383 MB adicionais de espaço em disco serão usados.
Você quer continuar [S/n]? 
AVISO: Os pacotes a seguir não podem ser autenticados!
  libqgis2.0.1 python-qgis-common python-qgis qgis-providers-common
  qgis-providers qgis-common qgis qgis-plugin-globe-common qgis-plugin-globe
  qgis-plugin-grass-common qgis-plugin-grass
Instalar estes pacotes sem verificação [s/N]? s
Obter:1 http://ftp.de.debian.org/debian/ wheezy/main libqscintilla2-8 i386 2.6.2-2 [1.142 kB]
Obter:2 http://ftp.de.debian.org/debian/ wheezy/main qdbus i386 4:4.8.2+dfsg-11 [69,5 kB]
Obter:3 http://ftp.de.debian.org/debian/ wheezy/main libqt4-dbus i386 4:4.8.2+dfsg-11 [46,3 kB]
Obter:4 http://ftp.de.debian.org/debian/ wheezy/main libqwt6 i386 6.0.0-1.2 [479 kB]
Obter:5 http://ftp.de.debian.org/debian/ wheezy/main libzip2 i386 0.10.1-1.1 [30,8 kB]
Obter:6 http://ftp.de.debian.org/debian/ wheezy/main python-cairo i386 1.8.8-1+b2 [73,5 kB]
Obter:7 http://ftp.de.debian.org/debian/ wheezy/main python-dateutil all 1.5+dfsg-0.1 [55,3 kB]
Obter:8 http://ftp.de.debian.org/debian/ wheezy/main python-egenix-mxtools i386 3.2.1-1.1 [108 kB]
Obter:9 http://ftp.de.debian.org/debian/ wheezy/main python-egenix-mxdatetime i386 3.2.1-1.1 [111 kB]
Obter:10 http://ftp.de.debian.org/debian/ wheezy/main python-gobject-2 i386 2.28.6-10 [527 kB]
Obter:11 http://ftp.de.debian.org/debian/ wheezy/main python-gtk2 i386 2.24.0-3+b1 [1.671 kB]
Obter:12 http://ftp.de.debian.org/debian/ wheezy/main python-glade2 i386 2.24.0-3+b1 [45,3 kB]
Obter:13 http://ftp.de.debian.org/debian/ wheezy/main python-gobject all 3.2.2-2 [162 kB]
Obter:14 http://ftp.de.debian.org/debian/ wheezy/main python-matplotlib-data all 1.1.1~rc2-1 [2.057 kB]
Obter:15 http://ftp.de.debian.org/debian/ wheezy/main python-pyparsing all 1.5.6+dfsg1-2 [64,7 kB]
Obter:16 http://ftp.de.debian.org/debian/ wheezy/main python-tz all 2012c-1 [39,9 kB]
Obter:17 http://ftp.de.debian.org/debian/ wheezy/main python-matplotlib i386 1.1.1~rc2-1 [2.659 kB]
Obter:18 http://ftp.de.debian.org/debian/ wheezy/main python-psycopg2 i386 2.4.5-1 [250 kB]
Obter:19 http://ftp.de.debian.org/debian/ wheezy/main python-sip i386 4.13.3-2 [152 kB]
Obter:20 http://ftp.de.debian.org/debian/ wheezy/main python-qt4 i386 4.9.3-4 [5.650 kB]
Obter:21 http://ftp.de.debian.org/debian/ wheezy/main python-qscintilla2 i386 2.6.2-2 [418 kB]
Obter:22 http://ftp.de.debian.org/debian/ wheezy/main python-tk i386 2.7.3-1 [49,2 kB]
Obter:23 http://ftp.de.debian.org/debian/ wheezy/main gdal-bin i386 1.9.0-3.1 [328 kB]
Obter:24 http://ftp.de.debian.org/debian/ wheezy/main libosgearth1 i386 2.0+dfsg-4+b3 [7.143 kB]
Obter:25 http://ftp.de.debian.org/debian/ wheezy/main libspatialindex1 i386 1.7.0-1 [370 kB]
Obter:26 http://ftp.de.debian.org/debian/ wheezy/main python-gdal i386 1.9.0-3.1 [730 kB]
Baixados 24,4 MB em 8min 18s (49,0 kB/s)                                       
Extraíndo templates de pacotes : 100%
A seleccionar pacote anteriormente não seleccionado libaudio2:i386.
(Lendo banco de dados ... 81651 ficheiros e directórios actualmente instalados.)
Desempacotando libaudio2:i386 (de .../libaudio2_1.9.3-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libavformat53:i386.
Desempacotando libavformat53:i386 (de .../libavformat53_6%3a0.8.6-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libavdevice53:i386.
Desempacotando libavdevice53:i386 (de .../libavdevice53_6%3a0.8.6-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libmng1:i386.
Desempacotando libmng1:i386 (de .../libmng1_1.0.10-3_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libpostproc52:i386.
Desempacotando libpostproc52:i386 (de .../libpostproc52_6%3a0.8.6-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqtcore4:i386.
Desempacotando libqtcore4:i386 (de .../libqtcore4_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-xml:i386.
Desempacotando libqt4-xml:i386 (de .../libqt4-xml_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqtdbus4:i386.
Desempacotando libqtdbus4:i386 (de .../libqtdbus4_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-network:i386.
Desempacotando libqt4-network:i386 (de .../libqt4-network_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-script:i386.
Desempacotando libqt4-script:i386 (de .../libqt4-script_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-sql:i386.
Desempacotando libqt4-sql:i386 (de .../libqt4-sql_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-xmlpatterns:i386.
Desempacotando libqt4-xmlpatterns:i386 (de .../libqt4-xmlpatterns_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqtgui4:i386.
Desempacotando libqtgui4:i386 (de .../libqtgui4_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-declarative:i386.
Desempacotando libqt4-declarative:i386 (de .../libqt4-declarative_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-designer:i386.
Desempacotando libqt4-designer:i386 (de .../libqt4-designer_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-help:i386.
Desempacotando libqt4-help:i386 (de .../libqt4-help_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-opengl:i386.
Desempacotando libqt4-opengl:i386 (de .../libqt4-opengl_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-scripttools:i386.
Desempacotando libqt4-scripttools:i386 (de .../libqt4-scripttools_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-sql-mysql:i386.
Desempacotando libqt4-sql-mysql:i386 (de .../libqt4-sql-mysql_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-svg:i386.
Desempacotando libqt4-svg:i386 (de .../libqt4-svg_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-test:i386.
Desempacotando libqt4-test:i386 (de .../libqt4-test_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqtassistantclient4:i386.
Desempacotando libqtassistantclient4:i386 (de .../libqtassistantclient4_4.6.3-4_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqtwebkit4:i386.
Desempacotando libqtwebkit4:i386 (de .../libqtwebkit4_2.2.1-5_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libswscale2:i386.
Desempacotando libswscale2:i386 (de .../libswscale2_6%3a0.8.6-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libtiff5:i386.
Desempacotando libtiff5:i386 (de .../libtiff5_4.0.2-6_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libwmf0.2-7:i386.
Desempacotando libwmf0.2-7:i386 (de .../libwmf0.2-7_0.2.8.4-10.3_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libxss1:i386.
Desempacotando libxss1:i386 (de .../libxss1_1%3a1.2.2-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado tcl8.5.
Desempacotando tcl8.5 (de .../tcl8.5_8.5.11-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado tk8.5.
Desempacotando tk8.5 (de .../tk8.5_8.5.11-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado blt.
Desempacotando blt (de .../archives/blt_2.4z-4.2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado fonts-lyx.
Desempacotando fonts-lyx (de .../fonts-lyx_2.0.3-3_all.deb) ...
A seleccionar pacote anteriormente não seleccionado gsfonts.
Desempacotando gsfonts (de .../gsfonts_1%3a8.11+urwcyr1.0.7~pre44-4.2_all.deb) ...
A seleccionar pacote anteriormente não seleccionado ghostscript.
Desempacotando ghostscript (de .../ghostscript_9.05~dfsg-6.3_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-numpy.
Desempacotando python-numpy (de .../python-numpy_1%3a1.6.2-1.2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado grass-core.
Desempacotando grass-core (de .../grass-core_6.4.2-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libcoin60.
Desempacotando libcoin60 (de .../libcoin60_3.1.3-2.2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libglade2-0.
Desempacotando libglade2-0 (de .../libglade2-0_1%3a2.6.4-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libgraphicsmagick3.
Desempacotando libgraphicsmagick3 (de .../libgraphicsmagick3_1.3.16-1.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libgsl0ldbl.
Desempacotando libgsl0ldbl (de .../libgsl0ldbl_1.15+dfsg.2-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libiso9660-8.
Desempacotando libiso9660-8 (de .../libiso9660-8_0.83-4_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libmad0.
Desempacotando libmad0 (de .../libmad0_0.15.1b-7_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libopenthreads14.
Desempacotando libopenthreads14 (de .../libopenthreads14_3.0.1-4_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libxine1-bin.
Desempacotando libxine1-bin (de .../libxine1-bin_1.1.21-1+b1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libxine1-ffmpeg.
Desempacotando libxine1-ffmpeg (de .../libxine1-ffmpeg_1.1.21-1+b1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libvcdinfo0.
Desempacotando libvcdinfo0 (de .../libvcdinfo0_0.7.24+dfsg-0.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libxine1-misc-plugins.
Desempacotando libxine1-misc-plugins (de .../libxine1-misc-plugins_1.1.21-1+b1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libxine1-plugins.
Desempacotando libxine1-plugins (de .../libxine1-plugins_1.1.21-1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado libxine1.
Desempacotando libxine1 (de .../libxine1_1.1.21-1+b1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libopenscenegraph80.
Desempacotando libopenscenegraph80 (de .../libopenscenegraph80_3.0.1-4_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqscintilla2-8.
Desempacotando libqscintilla2-8 (de .../libqscintilla2-8_2.6.2-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado qdbus.
Desempacotando qdbus (de .../qdbus_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqt4-dbus:i386.
Desempacotando libqt4-dbus:i386 (de .../libqt4-dbus_4%3a4.8.2+dfsg-11_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqwt6.
Desempacotando libqwt6 (de .../libqwt6_6.0.0-1.2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libzip2.
Desempacotando libzip2 (de .../libzip2_0.10.1-1.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-cairo.
Desempacotando python-cairo (de .../python-cairo_1.8.8-1+b2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-dateutil.
Desempacotando python-dateutil (de .../python-dateutil_1.5+dfsg-0.1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado python-egenix-mxtools.
Desempacotando python-egenix-mxtools (de .../python-egenix-mxtools_3.2.1-1.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-egenix-mxdatetime.
Desempacotando python-egenix-mxdatetime (de .../python-egenix-mxdatetime_3.2.1-1.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-gobject-2.
Desempacotando python-gobject-2 (de .../python-gobject-2_2.28.6-10_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-gtk2.
Desempacotando python-gtk2 (de .../python-gtk2_2.24.0-3+b1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-glade2.
Desempacotando python-glade2 (de .../python-glade2_2.24.0-3+b1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-gobject.
Desempacotando python-gobject (de .../python-gobject_3.2.2-2_all.deb) ...
A seleccionar pacote anteriormente não seleccionado python-matplotlib-data.
Desempacotando python-matplotlib-data (de .../python-matplotlib-data_1.1.1~rc2-1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado python-pyparsing.
Desempacotando python-pyparsing (de .../python-pyparsing_1.5.6+dfsg1-2_all.deb) ...
A seleccionar pacote anteriormente não seleccionado python-tz.
Desempacotando python-tz (de .../python-tz_2012c-1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado python-matplotlib.
Desempacotando python-matplotlib (de .../python-matplotlib_1.1.1~rc2-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-psycopg2.
Desempacotando python-psycopg2 (de .../python-psycopg2_2.4.5-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-sip.
Desempacotando python-sip (de .../python-sip_4.13.3-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-qt4.
Desempacotando python-qt4 (de .../python-qt4_4.9.3-4_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-qscintilla2.
Desempacotando python-qscintilla2 (de .../python-qscintilla2_2.6.2-2_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-tk.
Desempacotando python-tk (de .../python-tk_2.7.3-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado gdal-bin.
Desempacotando gdal-bin (de .../gdal-bin_1.9.0-3.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libosgearth1.
Desempacotando libosgearth1 (de .../libosgearth1_2.0+dfsg-4+b3_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libspatialindex1.
Desempacotando libspatialindex1 (de .../libspatialindex1_1.7.0-1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado libqgis2.0.1.
Desempacotando libqgis2.0.1 (de .../libqgis2.0.1_2.0.1-2+wheezy1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-gdal.
Desempacotando python-gdal (de .../python-gdal_1.9.0-3.1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado python-qgis-common.
Desempacotando python-qgis-common (de .../python-qgis-common_2.0.1-2+wheezy1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado python-qgis.
Desempacotando python-qgis (de .../python-qgis_2.0.1-2+wheezy1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis-providers-common.
Desempacotando qgis-providers-common (de .../qgis-providers-common_2.0.1-2+wheezy1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis-providers.
Desempacotando qgis-providers (de .../qgis-providers_2.0.1-2+wheezy1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis-common.
Desempacotando qgis-common (de .../qgis-common_2.0.1-2+wheezy1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis.
Desempacotando qgis (de .../qgis_2.0.1-2+wheezy1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis-plugin-globe-common.
Desempacotando qgis-plugin-globe-common (de .../qgis-plugin-globe-common_2.0.1-2+wheezy1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis-plugin-globe.
Desempacotando qgis-plugin-globe (de .../qgis-plugin-globe_2.0.1-2+wheezy1_i386.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis-plugin-grass-common.
Desempacotando qgis-plugin-grass-common (de .../qgis-plugin-grass-common_2.0.1-2+wheezy1_all.deb) ...
A seleccionar pacote anteriormente não seleccionado qgis-plugin-grass.
Desempacotando qgis-plugin-grass (de .../qgis-plugin-grass_2.0.1-2+wheezy1_i386.deb) ...
A acrescentar 'desvio de /usr/bin/qgis para /usr/bin/qgis.bin por qgis-plugin-grass'
A acrescentar 'desvio de /usr/bin/qbrowser para /usr/bin/qbrowser.bin por qgis-plugin-grass'
Processando gatilhos para libgdk-pixbuf2.0-0:i386 ...
Processando gatilhos para menu ...
Processando gatilhos para man-db ...
Processando gatilhos para fontconfig ...
Processando gatilhos para hicolor-icon-theme ...
Processando gatilhos para desktop-file-utils ...
Processando gatilhos para gnome-menus ...
Processando gatilhos para mime-support ...
Processando gatilhos para shared-mime-info ...
Configurando libaudio2:i386 (1.9.3-5) ...
Configurando libavformat53:i386 (6:0.8.6-1) ...
Configurando libavdevice53:i386 (6:0.8.6-1) ...
Configurando libmng1:i386 (1.0.10-3) ...
Configurando libpostproc52:i386 (6:0.8.6-1) ...
Configurando libqtcore4:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-xml:i386 (4:4.8.2+dfsg-11) ...
Configurando libqtdbus4:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-network:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-script:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-sql:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-xmlpatterns:i386 (4:4.8.2+dfsg-11) ...
Configurando libqtgui4:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-declarative:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-designer:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-help:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-opengl:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-scripttools:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-sql-mysql:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-svg:i386 (4:4.8.2+dfsg-11) ...
Configurando libqt4-test:i386 (4:4.8.2+dfsg-11) ...
Configurando libqtassistantclient4:i386 (4.6.3-4) ...
Configurando libqtwebkit4:i386 (2.2.1-5) ...
Configurando libswscale2:i386 (6:0.8.6-1) ...
Configurando libtiff5:i386 (4.0.2-6) ...
Configurando libwmf0.2-7:i386 (0.2.8.4-10.3) ...
Configurando libxss1:i386 (1:1.2.2-1) ...
Configurando tcl8.5 (8.5.11-2) ...
update-alternatives: a usar /usr/bin/tclsh8.5 para disponibilizar /usr/bin/tclsh (tclsh) em modo automático
Configurando tk8.5 (8.5.11-2) ...
update-alternatives: a usar /usr/bin/wish8.5 para disponibilizar /usr/bin/wish (wish) em modo automático
Configurando blt (2.4z-4.2) ...
Configurando fonts-lyx (2.0.3-3) ...
Configurando gsfonts (1:8.11+urwcyr1.0.7~pre44-4.2) ...
Configurando ghostscript (9.05~dfsg-6.3) ...
Configurando python-numpy (1:1.6.2-1.2) ...
Configurando grass-core (6.4.2-2) ...
Configurando libcoin60 (3.1.3-2.2) ...
Configurando libglade2-0 (1:2.6.4-1) ...
Configurando libgraphicsmagick3 (1.3.16-1.1) ...
Configurando libgsl0ldbl (1.15+dfsg.2-2) ...
Configurando libiso9660-8 (0.83-4) ...
Configurando libmad0 (0.15.1b-7) ...
Configurando libopenthreads14 (3.0.1-4) ...
Configurando libxine1-bin (1.1.21-1+b1) ...
Configurando libxine1-ffmpeg (1.1.21-1+b1) ...
Configurando libvcdinfo0 (0.7.24+dfsg-0.1) ...
Configurando libxine1-misc-plugins (1.1.21-1+b1) ...
Configurando libxine1-plugins (1.1.21-1) ...
Configurando libxine1 (1.1.21-1+b1) ...
Configurando libopenscenegraph80 (3.0.1-4) ...
Configurando libqscintilla2-8 (2.6.2-2) ...
Configurando qdbus (4:4.8.2+dfsg-11) ...
Configurando libqt4-dbus:i386 (4:4.8.2+dfsg-11) ...
Configurando libqwt6 (6.0.0-1.2) ...
Configurando libzip2 (0.10.1-1.1) ...
Configurando python-cairo (1.8.8-1+b2) ...
Configurando python-dateutil (1.5+dfsg-0.1) ...
Configurando python-egenix-mxtools (3.2.1-1.1) ...
Configurando python-egenix-mxdatetime (3.2.1-1.1) ...
Configurando python-gobject-2 (2.28.6-10) ...
Configurando python-gtk2 (2.24.0-3+b1) ...
Configurando python-glade2 (2.24.0-3+b1) ...
Configurando python-gobject (3.2.2-2) ...
Configurando python-matplotlib-data (1.1.1~rc2-1) ...
Configurando python-pyparsing (1.5.6+dfsg1-2) ...
Configurando python-tz (2012c-1) ...
Configurando python-matplotlib (1.1.1~rc2-1) ...
Configurando python-psycopg2 (2.4.5-1) ...
Configurando python-sip (4.13.3-2) ...
Configurando python-qt4 (4.9.3-4) ...
Configurando python-qscintilla2 (2.6.2-2) ...
Configurando python-tk (2.7.3-1) ...
Configurando gdal-bin (1.9.0-3.1) ...
Configurando libosgearth1 (2.0+dfsg-4+b3) ...
Configurando libspatialindex1 (1.7.0-1) ...
Configurando libqgis2.0.1 (2.0.1-2+wheezy1) ...
Configurando python-gdal (1.9.0-3.1) ...
Configurando python-qgis-common (2.0.1-2+wheezy1) ...
Configurando python-qgis (2.0.1-2+wheezy1) ...
Configurando qgis-providers-common (2.0.1-2+wheezy1) ...
Qt: Session management error: None of the authentication protocols specified are supported
Synchronizing CRS database with GDAL/PROJ definitions.
Loaded 462/463 from /usr/share/gdal/1.9/gcs.csv
Loaded 3709/3750 from /usr/share/gdal/1.9/pcs.csv
Loaded 129/130 from /usr/share/gdal/1.9/vertcs.csv
Loaded 32/33 from /usr/share/gdal/1.9/compdcs.csv
Loaded 114/115 from /usr/share/gdal/1.9/geoccs.csv
Loading epsg.wkt
Loading esri_extra.wkt
4898 WKTs loaded
CRS update (inserted:1120 updated:761 deleted:1 errors:0)
1881 CRSs updated.
Configurando qgis-providers (2.0.1-2+wheezy1) ...
Configurando qgis-common (2.0.1-2+wheezy1) ...
Configurando qgis (2.0.1-2+wheezy1) ...
Configurando qgis-plugin-globe-common (2.0.1-2+wheezy1) ...
Configurando qgis-plugin-globe (2.0.1-2+wheezy1) ...
Configurando qgis-plugin-grass-common (2.0.1-2+wheezy1) ...
Configurando qgis-plugin-grass (2.0.1-2+wheezy1) ...
Processando gatilhos para menu ...
Processando gatilhos para python-support ...
</pre>

# baixar para a gdt
* [vbox](http://dlc.sun.com.edgesuite.net/virtualbox/4.2.18/UserManual.pdf)
* artigos q estao no chrome da gdt e q irao para o pkt