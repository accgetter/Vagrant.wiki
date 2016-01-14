### テスト用サーバ起動方法

```
$ cd Vagrant/
$ mkdir xxxx
$ vagrant init chef/centos-7.0
```
xxxx 任意の名前
chef/centos-7.0　は任意でOK。設定可能なものは以下のサイトにあるもの。
[https://atlas.hashicorp.com/boxes/search?utm_source=vagrantcloud.com&vagrantcloud=1](https://atlas.hashicorp.com/boxes/search?utm_source=vagrantcloud.com&vagrantcloud=1)

```
$ vim Vagrantfile
```
node.vm.box をコメントアウトして以下を追記
```
  # 追記
  config.vm.define "host" do |node|
    node.vm.box = "chef/centos-7.0"
    node.vm.hostname = "host"
    node.vm.network :private_network, ip: "192.168.43.51"
  end
```
起動&ステータス確認
```
$ vagrant up
$ vagrant status
```