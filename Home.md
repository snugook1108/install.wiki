```shell
wget https://ftp.gnu.org/gnu/gcc/gcc-5.4.0/gcc-5.4.0.tar.gz
tar xzf gcc-5.4.0.tar.gz
cd gcc-5.4.0
wget https://ftp://gcc.gnu.org/pub/gcc/infrastructure/mpfr-2.4.2.tar.bz2
./contrib/download_prerequisites
cd ..
mkdir objdir
cd objdir
../gcc-5.4.0/configure --prefix=$HOME/gcc-5.4.0 \
 --enable-languages=c,c++,fortran --disable-nls \
--with-ld=/bin/ld --with-nm=/bin/nm \
--with-as=/usr/bin/as --disable-multilib 
make
make install
rm -rf ~/objdir
rm -rf ~/gcc-5.4.0.tar.gz
export PATH=$HOME/gcc-5.4.0/bin:$PATH
export LD_LIBRARY_PATH=$HOME/gcc-5.4.0/lib:$HOME/gcc-5.4.0/lib64:$LD_LIBRARY_PATH
```

```shell
wget https://ftp.gnu.org/gnu/gcc/gcc-8.3.0/gcc-8.3.0.tar.gz
tar xzf gcc-8.3.0.tar.gz
cd gcc-8.3.0
wget https://gcc.gnu.org/pub/gcc/infrastructure/gmp-6.1.0.tar.bz2
wget https://gcc.gnu.org/pub/gcc/infrastructure/isl-0.18.tar.bz2
wget https://gcc.gnu.org/pub/gcc/infrastructure/mpfr-3.1.4.tar.bz2
wget https://gcc.gnu.org/pub/gcc/infrastructure/mpc-1.0.3.tar.gz
./contrib/download_prerequisites
cd ..
mkdir objdir
cd objdir
../gcc-8.3.0/configure --prefix=$HOME/gcc-8.3.0 \
--disable-multilib \
--enable-languages=c,c++,fortran,jit \
--enable-checking=release \
--enable-host-shared \
--with-pic
make
make install
rm -rf ~/objdir
rm -rf ~/gcc-8.3.0.tar.gz
export PATH=$HOME/gcc-8.3.0/bin:$PATH
export LD_LIBRARY_PATH=$HOME/gcc-8.3.0/lib:$HOME/gcc-8.3.0/lib64:$LD_LIBRARY_PATH
```
```shell
wget https://ftp.gnu.org/gnu/gcc/gcc-9.2.0/gcc-9.2.0.tar.gz
tar xzf gcc-9.2.0.tar.gz
cd gcc-9.2.0
./contrib/download_prerequisites
cd ..
mkdir objdir
cd objdir
../gcc-9.2.0/configure --prefix=$HOME/gcc-9.2.0 \
--disable-multilib \
--enable-languages=c,c++,fortran,jit \
--enable-checking=release \
--enable-host-shared \
--with-pic
make
make install
rm -rf ~/objdir
rm -rf ~/gcc-9.2.0.tar.gz
export PATH=$HOME/gcc-9.2.0/bin:$PATH
export LD_LIBRARY_PATH=$HOME/gcc-8.3.0/lib:$HOME/gcc-8.3.0/lib64:$LD_LIBRARY_PATH
```
