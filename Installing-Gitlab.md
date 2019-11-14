useful tools ==> kubernetes/prometheus/grafana/helm/kubectl/postfix/nodejs
* sudo apt-get install -y postgresql postgresql-client libpq-dev postgresql-contrib
* sudo -u postgres psql -d template1 -c "CREATE USER git CREATEDB;"
* sudo -u postgres psql -d template1 -c "CREATE EXTENSION IF NOT EXISTS pg_trgm;"
* sudo -u postgres psql -d template1 -c "CREATE DATABASE gitlabhq_production OWNER git;"
* sudo -u git -H psql -d gitlabhq_production

# Redis Installation
* sudo apt-get install redis-server
* sudo cp /etc/redis/redis.conf /etc/redis/redis.conf.orig
* sudo sed 's/^port .*/port 0/' /etc/redis/redis.conf.orig | sudo tee /etc/redis/redis.conf

# GitLab Installation
* sudo -u git -H git clone https://gitlab.com/gitlab-org/gitlab-ce.git -b 12-0-stable gitlab