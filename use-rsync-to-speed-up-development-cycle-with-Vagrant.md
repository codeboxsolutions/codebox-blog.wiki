I want to set up my machine that enables me to
* develop code in a production like environment
* switch back and forth between different development environments for different projects

then I run multiple virtual machines and use Vagrant to simplify the process. So, my development cycle is this:
* write code in the host machine
* source code go through synced folders to virtual machines
* web browsers from host machine request web server from virtual machines

bottle neck of this cycle is at file transfer processes. they are syncing and transferring.

there're several ways: http://mitchellh.com/comparing-filesystem-performance-in-virtual-machines

i tried
* virtual box shared folder
* virtual box shared folder with NFS
* virtual box shared folder with NFS and cached file plugin

and now virtual box using rsync satisfies me. thanks to this article: http://www.midwesternmac.com/blogs/jeff-geerling/nfs-rsync-and-shared-folder
but this approach has some problems. apply these fix:
* use vagrant version > 1.7.
* use plugin https://github.com/smerrill/vagrant-gatling-rsync

for rails development: disable asset debug mode.