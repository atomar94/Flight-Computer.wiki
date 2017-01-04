Code is written on the rpi, which runs a flavor of Debian.


# Boost Libraries

We use boost libraries v1.6.3. Instructions for building with them is [here.](http://www.boost.org/doc/libs/1_63_0/more/getting_started/unix-variants.html#build-a-simple-program-using-boost)

In the makefile there is a flag that points to the installation location of boost libraries. You can change it if you need, but it's recommended you put your boost libraries in /usr/local/boost_1_63_0

I downloaded the [*.tar.bz2 file here](http://www.boost.org/users/history/version_1_63_0.html) and in the terminal navigated to /usr/local/ and ran 

    sudo tar xvjf /path/of/file

Boost isn't included in the git repo because it's freaking massive.