## pgvector

```
git clone https://github.com/ankane/pgvector.git
cd pgvector
make
make install
```

## postgis latest version for pg 15

```
brew install postgis

sudo mkdir /opt/postgis
sudo chown $(whoami):admin /opt/postgis
cd /opt
sudo wget http://postgis.net/stuff/postgis-3.3.3dev.tar.gz
tar -xvzf postgis-3.3.3dev.tar.gz -C postgis
cd postgis/postgis-3.3.3dev
./configure --with-projdir=/opt/homebrew/opt/proj --with-protobufdir=/opt/homebrew/opt/protobuf-c --with-pgconfig=/opt/homebrew/opt/postgresql@15/bin/pg_config --with-jsondir=/opt/homebrew/opt/json-c "LDFLAGS=$LDFLAGS -L/opt/homebrew/Cellar/gettext/0.21.1/lib" "CFLAGS=-I/opt/homebrew/Cellar/gettext/0.21.1/include"
make 
make install
```