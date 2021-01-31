**Sebelum Docker**

- Biasanya aplikasi yang udah dibuat akan di deploy ke server di production
- di server nya otomatis kita install hal hal yang kita butuhkan kayak OS, web server dll.

**Setelah Docker**

- Docker akan nge bundle semua hal yang dibutuhkan, seperti web server, database, library, runtime
- Dengan docker kita gak perlu install hal hal seperti yang kita butuhkan di setiap server yang akan jadi deployment
- Docker bukanlah VM
- Docker merupakan container

**Virtual Machine**

- Dalam VM biasanya kita akan menginstall VM Manager/Hypervisor-> contoh: VMWare, VirtualBox
- Saat kita menginstall VM, biasanya disitu kita akan menginstall app depedency dan applicationnya

**Container**

- Container akan menggunakan OS bawaan container manager nya
- Container Manager bisa mengisolate supaya jika terjadi masalah di aplikasi itu tidak mempengaruhi OS nya
- Docker sebenarnya menggunakan linux

## **Docker Architecture**

- Saat kita menginstall docker, sebenernya kita install docker client dan docker server
- Docker server biasa juga dikenal sebagai DOCKER_HOST
- Aplikasi docker client itu cuma terminal aja
- Saat kita input perintah, biasanya docker client ngirim perintahnya ke docker server
- Docker server digunakan untuk manajemen container docker, image docker, dan juga terkoneksi ke registry container

**Container Registry**

- merupakan tempat yang digunakan untuk menyimpan image docker
- disimpan di registry sebelum di deploy ke docker server
- kenapa ga langsung ditaro di server? karena di production bisa jadi docker server nya multiple
- jadi cukup simpen di registry, nanti dari server ngambil dari registry
- bisa support multiple version (tagging)

**Image**

- Image adalah hasil distribution file atau bundle dari aplikasi kita
- Image akan dideploy ke registry
- Image tidak sama dengan Installer
- Image adalah aplikasi yang siap dijalankan

**Container**

- Container adalah image yang kita running
- Kita bisa running beberapa container dari image yang sama

**Membuat Image**

- untuk membuat image kita harus membuat DockerFile
