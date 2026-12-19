# -*- mode: ruby -*-
# vim: set ft=ruby :
ENV['VAGRANT_SERVER_URL'] = 'https://vagrant.elab.pro'


Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.provider "virtualbox" do |v|
        v.memory = 1512
        v.cpus = 2
  end



  # Машина web — свой provision
  config.vm.define "backup" do |bk|
    bk.vm.host_name = "backup"
    bk.vm.network "private_network", ip: "192.168.57.11"
    bk.vm.disk :disk, size: "2GB", name: "disk1"

    bk.vm.provision "disk", type: "shell", inline: <<-SHELL
    mkdir -p /var/backup

    DISKS=($(lsblk -dno NAME,SIZE,MOUNTPOINT | awk '$2=="2G" && $3=="" {print "/dev/"$1}' | sort))
   

    for D in "${DISKS[@]}"; do
     if ! blkid "$D" >/dev/null 2>&1; then mkfs.ext4 -F "$D"; fi
     UUID1=$(blkid -s UUID -o value "${DISKS[0]}")
     grep -q "$UUID1" /etc/fstab || echo "UUID=$UUID1 /var/backup ext4 defaults 0 2" >> /etc/fstab
    done

    mount -a
    if [ -n "$(ls /var/backup 2>/dev/null)" ]; then rm -r /var/backup/*; fi
    
    SHELL
  end
 
  config.vm.define "client" do |cl|
    cl.vm.host_name = "client"
    cl.vm.network "private_network", ip: "192.168.57.12"

  end

  config.vm.provision "common", type: "shell", inline: <<-SHELL
    cat /vagrant/ansible_key.pub >> /home/vagrant/.ssh/authorized_keys
  SHELL

end

