# -*- mode: ruby -*-
# vim: set ft=ruby :
ENV['VAGRANT_SERVER_URL'] = 'https://vagrant.elab.pro'

boxes = [
{ :name => "web",
  :ip => "192.168.57.10",
},
{ :name => "log",
  :ip => "192.168.57.15",
},
{ :name => "log2",
  :ip => "192.168.57.20",
}
]

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  boxes.each do |opts|
   config.vm.define opts[:name] do |cfg|
     cfg.vm.provider "virtualbox" do |v|
        v.memory = 1512
        v.cpus = 2
     end

     cfg.vm.hostname = opts[:name]
     cfg.vm.network "private_network", ip: opts[:ip]
   end
  end
end


