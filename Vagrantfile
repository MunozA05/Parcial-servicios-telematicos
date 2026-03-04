# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

        config.vm.define :servidor do |servidor|
                servidor.vm.box = "bento/ubuntu-22.04"
                servidor.vm.network :private_network, ip: "192.168.50.3"
                servidor.vm.hostname = "servidor"
                servidor.vm.network "forwarded_port", guest: 80, host: 8080, auto_correct: true
        end

        config.vm.define :esclavo do |esclavo|
                esclavo.vm.box = "bento/ubuntu-22.04"
                esclavo.vm.network :private_network, ip: "192.168.50.4"
                esclavo.vm.hostname = "esclavo"   
        end

        config.vm.define :cliente do |cliente|
                cliente.vm.box = "bento/ubuntu-22.04"
                cliente.vm.network :private_network, ip: "192.168.50.2"
                cliente.vm.hostname = "cliente"
        end
end
