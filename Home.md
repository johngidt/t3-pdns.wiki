Welcome to the t3-pdns wiki!

https://stackoverflow.com/questions/45509641/possible-to-use-chef-variables-within-inspec

https://supermarket.chef.io/cookbooks/export-node

http://www.hurryupandwait.io/blog/accessing-chef-node-attributes-from-kitchen-tests

```
# /opt/kitchen/nodes/default-centos-7.json
# node = json('/tmp/kitchen_chef_node.json').params
node = json('/opt/kitchen/nodes/default-centos-7.json').params
p node['name']
p node['automatic']['machinename']
p node['automatic']['virtualization']
p node['automatic']['idt']
p node['default']['idt']
p node['automatic']['idt']
p node['automatic']['ec2']
```
```
"default-centos-7"
"dokken"
{"systems"=>{"vbox"=>"guest", "bhyve"=>"guest", "docker"=>"guest"}, "system"=>"docker", "role"=>"guest"}
{"datacenter"=>"default"}
{"amazon1"=>{"awslogs_version"=>"1.1.4-1.12.amzn1"}, "amazon2"=>{"awslogs_version"=>"1.1.4-3.amzn2"}, "domain"=>"kitchen.idt.net", "gf"=>"legacy"}
{"datacenter"=>"default"}
nil
```