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

## Diagram Arsitektur VM
![deepseek_mermaid_20250522_c92410](https://github.com/user-attachments/assets/983ea73c-f812-4775-a394-b2ba3548aec9)


