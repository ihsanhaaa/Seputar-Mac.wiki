# Silahkan buat file dd untuk membackup data yang ada pada flashdisk, kalau ingin melewati step ini juga boleh

`diskutil list`

`sudo dd if=/dev/disk2 of=flashdrive_backup.img`



# Menggunakan photorec (termasuk dalam package TestDisk)

`brew install testdisk`

`diskutil list`

`sudo photorec flashdrive_backup.img`


