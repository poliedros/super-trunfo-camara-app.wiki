# Passos

1. Rodar curl comopegueicovid.com.br
2. Rodar curl <ip do cluster (ingress)>
3. Rodar curl <ip do service>

# Solucoes

1. Site está off. Investigue mais.
2. Possivel problema no ingress. Pegue o nome da pod do ingress e leia o log.
3. Possivel problema no service ou pod. Pegue o nome da service e leia o log.