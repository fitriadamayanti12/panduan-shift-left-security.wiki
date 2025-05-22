# Panduan Komprehensif TheHive 5.2.15-3 di Virtual Machine
## Persyaratan Sistem Virtual Machine
<img width="613" alt="new persyaratan" src="https://github.com/user-attachments/assets/7d346adc-8104-4173-9ed0-14718e85ed23" />


## 1. Persiapan Virtual Machine
### 1.1. Konfigurasi Hypervisor
`VBoxManage createvm --name "TheHive-VM" --ostype "Ubuntu_64" --register`
`VBoxManage modifyvm "TheHive-VM" --cpus 4 --memory 8192 --vram 128`
`VBoxManage createhd --filename "TheHive-VM.vdi" --size 100000`
`VBoxManage storagectl "TheHive-VM" --name "SATA" --add sata`
`VBoxManage storageattach "TheHive-VM" --storagectl "SATA" --port 0 --device 0 --type hdd --medium "TheHive-VM.vdi"`

### 1.2. Instalasi Ubuntu 22.04
1. Mount ISO Ubuntu Server 22.04
2. Partisi disk:
   - `/ : 40GB`
   - `swap: 4GB`
   - `/var/lib/cassandra: 50GB (tersisa)`
3. Pilih paket:
   - OpenSSH Server
   - Basic Ubuntu Utilities

## 2. Konfigurasi Dasar VM
### 2.1. Update Sistem
`sudo apt update && sudo apt full-upgrade -y`
`sudo reboot`

### 2.2. Alokasi Resource
`sudo nano /etc/default/grub`
`GRUB_CMDLINE_LINUX_DEFAULT="transparent_hugepage=never numa=off"`
`sudo update-grub`

### 2.3. Konfigurasi Swap
`sudo sysctl vm.swappiness=1`
`echo 'vm.swappiness=1' | sudo tee -a /etc/sysctl.conf`


## 3. Instalasi Stack TheHive 5.2.15-3
### 3.1. Instalasi Java (Corretto 11)
`wget -O- https://apt.corretto.aws/corretto.key | sudo gpg --dearmor -o /usr/share/keyrings/corretto.gpg`
`echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" | sudo tee /etc/apt/sources.list.d/corretto.list`
`sudo apt update`
`sudo apt install -y java-11-amazon-corretto-jdk`
`# Verifikasi`
`java -version  # Output: Amazon Corretto 11.0.XX`

### 3.2. Instalasi Cassandra 4.0.12
`echo "deb [signed-by=/usr/share/keyrings/cassandra.gpg] https://debian.cassandra.apache.org 41x main" | sudo tee /etc/apt/sources.list.d/cassandra.list`
`curl https://downloads.apache.org/cassandra/KEYS | sudo gpg --dearmor -o /usr/share/keyrings/cassandra.gpg`
`sudo apt update`
`sudo apt install -y cassandra=4.0.12`
`# Optimasi untuk VM`
`sudo sed -i 's/Xms4G/Xms2G/g' /etc/cassandra/jvm-server.options`
`sudo sed -i 's/Xmx4G/Xmx4G/g' /etc/cassandra/jvm-server.options`

### 3.3. Instalasi Elasticsearch 7.17.13
`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch.gpg`
`echo "deb [signed-by=/usr/share/keyrings/elasticsearch.gpg] https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-7.x.list`
`sudo apt update`
`sudo apt install -y elasticsearch=7.17.13`
`# Konfigurasi khusus VM`
`sudo nano /etc/elasticsearch/elasticsearch.yml`

`cluster.name: thehive-vm`
`network.host: 0.0.0.0`
`discovery.type: single-node`
`bootstrap.memory_lock: true`

### 3.4. Instalasi TheHive 5.2.15-3
`wget -O- https://archives.strangebee.com/keys/strangebee.gpg | sudo gpg --dearmor -o /usr/share/keyrings/strangebee.gpg`
`echo "deb [signed-by=/usr/share/keyrings/strangebee.gpg] https://deb.strangebee.com thehive-5.2 main" | sudo tee /etc/apt/sources.list.d/thehive.list`
`sudo apt update`
`sudo apt install -y thehive5=5.2.15-3`


## 4. Konfigurasi Integrasi
### 4.1. File Konfigurasi TheHive
`sudo cp /etc/thehive/application.sample /etc/thehive/application.conf`
`sudo nano /etc/thehive/application.conf`

`http {`
  `address = "0.0.0.0"`
  `port = 9000`
`}`

`auth {`
  `provider = local`
  `local {`
    `maxLoginAttempts = 5`
  `}`
`}`

`storage {`
  `provider = cassandra`
  `cassandra {`
    `keyspace = thehive_vm`
    `contactPoints = ["127.0.0.1"]`
  `}`
`}`

`search {`
  `provider = elasticsearch`
  `elasticsearch {`
    `uri = "http://localhost:9200"`
    `index = thehive_vm`
  `}`
`}`


## 5. Manajemen Service
`# Start service`
`sudo systemctl enable --now cassandra elasticsearch thehive`
`# Verifikasi`
`sudo systemctl status cassandra elasticsearch thehive`
`# Log monitoring`
`journalctl -fu thehive`


## 6. Post-Instalasi
### 6.1. Konfigurasi Keamanan
`# Ubah password default`
`curl -XPOST -H 'Content-Type: application/json' -u admin@thehive.local:secret http://localhost:9000/api/v1/user/password/change -d '{`
  `"currentPassword": "secret",`
  `"newPassword": "P@ssw0rdVM2024!"`
`}'`
`# Blokir akses eksternal`
`sudo ufw allow from 192.168.1.0/24 to any port 9000  # Sesuaikan dengan jaringan lokal`


## 7. Integrasi TheHive 5.2.15-3 + Cortex 3.1.8-1
### Penambahan Persyaratan Sistem
<img width="548" alt="Cortex" src="https://github.com/user-attachments/assets/3b324238-b5c9-41e1-9d96-50ff620404b0" />

## 8. Instalasi Komponen Tambahan
### 8.1. Instalasi PostgreSQL 14
`# Tambahkan repositori`
`sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'`
`wget -qO- https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /usr/share/keyrings/postgresql.gpg`
`# Instal PostgreSQL`
`sudo apt update`
`sudo apt install -y postgresql-14`
`# Konfigurasi database Cortex`
`sudo -u postgres psql -c "CREATE DATABASE cortex;"`
`sudo -u postgres psql -c "CREATE USER cortex WITH PASSWORD 'C0rt3xVM2024!';"`
`sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE cortex TO cortex;"`

### 8.2. Instalasi RabbitMQ 3.12
`# Tambahkan repositori`
`curl -fsSL https://github.com/rabbitmq/signing-keys/releases/download/3.0/rabbitmq-release-signing-key.asc | sudo gpg --dearmor -o /usr/share/keyrings/rabbitmq.gpg`
`echo "deb [signed-by=/usr/share/keyrings/rabbitmq.gpg] https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-erlang/deb/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/rabbitmq.list`
`echo "deb [signed-by=/usr/share/keyrings/rabbitmq.gpg] https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-server/deb/ubuntu $(lsb_release -cs) main" | sudo tee -a /etc/apt/sources.list.d/rabbitmq.list`
`# Instal RabbitMQ`
`sudo apt update`
`sudo apt install -y erlang rabbitmq-server`
`# Konfigurasi service`
`sudo systemctl enable rabbitmq-server`
`sudo rabbitmq-plugins enable rabbitmq_management`
`# Buat user khusus`
`sudo rabbitmqctl add_user cortex_user "RabbitMQVM2024!"`
`sudo rabbitmqctl set_permissions -p / cortex_user ".*" ".*" ".*"`


## 9. Instalasi Cortex 3.1.8-1
### 9.1. Tambahkan Repositori
`wget -O- https://archives.strangebee.com/keys/strangebee.gpg | sudo gpg --dearmor -o /usr/share/keyrings/strangebee.gpg`
`echo "deb [signed-by=/usr/share/keyrings/strangebee.gpg] https://deb.strangebee.com cortex-3.1 main" | sudo tee /etc/apt/sources.list.d/cortex.list`

### 9.2. Instal Paket
sudo apt update
sudo apt install -y cortex=3.1.8-1


## 10. Konfigurasi Cortex
### 10.1. File Konfigurasi `(/etc/cortex/application.conf)`
`include "application.secret.conf"`

`http {`
  `host = "0.0.0.0"`
  `port = 9001`
`}`

`database {`
  `url = "jdbc:postgresql://localhost:5432/cortex"`
  `user = "cortex"`
  `password = "C0rt3xVM2024!"`
`}`

`elasticsearch {`
  `uri = "http://localhost:9200"`
  `index = "cortex"`
`}`

`rabbitmq {`
  `host = "localhost"`
  `port = 5672`
  `user = "cortex_user"`
  `password = "RabbitMQVM2024!"`
`}`

`auth {`
  `providers = [`
    `{`
      `type = "basic"`
      `name = "local"`
    `}`

### 10.2. Inisialisasi Database
`sudo -u cortex /usr/share/cortex/bin/cortex-db -v`


## 11. Integrasi Cortex dengan TheHive
### 11.1. Konfigurasi TheHive `(/etc/thehive/application.conf)`
`cortex {`
  `servers = [`
    `{`
      `name = "Cortex-VM"`
      `url = "http://localhost:9001"`
      `auth {`
        `type = "bearer"`
        `key = "CHANGE-ME-WITH-CORTEX-API-KEY"`
      `}`
    `}`
  `]`
`}`

### 11.2. Generate API Key Cortex
`# Akses CLI Cortex`
`sudo -u cortex /usr/share/cortex/bin/cortex-apikey -u admin`
`# Output: <COPY-THIS-API-KEY>`
`# Update konfigurasi TheHive`
`sudo sed -i "s/CHANGE-ME-WITH-CORTEX-API-KEY/<API-KEY>/g" /etc/thehive/application.conf`


## 12. Manajemen Service Terintegrasi
`# Aktifkan semua service`
`sudo systemctl enable --now \`
  `cassandra \`
  `elasticsearch \`
  `postgresql \`
  `rabbitmq-server \`
  `thehive \`
  `cortex`
`# Urutan start service`
`1. PostgreSQL & RabbitMQ`
`2. Elasticsearch`
`3. Cassandra`
`4. Cortex`
`5. TheHive`

## 13. Verifikasi Integrasi
### 13.1. Cek Status Cortex di TheHive
1. Akses `http://[VM_IP]:9000`
2. Navigasi ke `Admin > Analyzers`
3. Harus muncul daftar analyzer dari Cortex

### 13.2. Test Analisis IOC
`# Contoh via curl`
`curl -XPOST -H 'Authorization: Bearer <THEHIVE-API-KEY>' \`
  `-H 'Content-Type: application/json' \`
  `http://localhost:9000/api/v1/analyzer/domain_1.1/run \`
  `-d '{`
    `"data": "example.com",`
    `"dataType": "domain"`
  `}'`

## Diagram Arsitektur
![new diagram](https://github.com/user-attachments/assets/23abf73f-2d85-4a2b-8459-46f5bf0525b0)

