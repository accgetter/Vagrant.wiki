### テスト用サーバ起動方法

```
$ cd Vagrant/
$ mkdir xxxx
$ vagrant init chef/centos-7.0
```
xxxx 任意の名前

```
$ vim Vagrantfile
```
node.vm.box をコメントアウトして以下を追記
```
  # 追記
  config.vm.define "host" do |node|
    node.vm.box = "chef/centos-6.7"
    node.vm.hostname = "host"
    node.vm.network :private_network, ip: "192.168.43.51"
  end
```