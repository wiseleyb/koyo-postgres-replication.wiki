If you're working on the gem using docker might be easiest.

# Aliases

Some aliases used 

```
alias dcbundle='docker-compose run web bundle'
alias dccomp='docker-compose'
alias dccop='docker-compose run web rubocop'
alias dcup='docker-compose up'
alias dcdown='docker-compose down'
alias dcbuild='docker-compose build'
alias dccon='docker-compose run web bundle exec rails c'
alias dcexec='docker exec -it'
alias dcimplode='docker-compose down && docker rm -f $(docker ps -a -q); docker volume rm $(docker volume ls -q)'
alias dcls='docker container ls'
alias dcpsql='docker-compose exec db psql --u postgres'
alias dcrails='docker-compose run web bundle exec rails'
alias dcrake='docker-compose run web bundle exec rake'
alias dcreset='docker-compose down && docker rm -f $(docker ps -a -q); docker volume rm $(docker volume ls -q); docker-compose up --build'
alias dcreset_test='docker-compose run web bundle exec rake db:drop db:create db:test:prepare db:migrate EVN=test'
alias dcrspec='docker-compose run web bundle exec rspec'
```

# Running

Assuming you have [Docker](https://docs.docker.com/desktop/install/mac-install/) installed on your system and running you should just be able to run the following commands (using aliases above)

Build the image: `dcbuild`

Run 
* console: `dcbundle console`
* run postgres-client: `dcpsql`
* specs: `dcrspec`
* rubocop: `dccop`
