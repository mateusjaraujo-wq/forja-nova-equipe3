# Instância na Nuvem Ubuntu 24.04 e Acesso SSH

## Evidências
1. Painel do provedor de nuvem mostrando a instância **Ubuntu 24.04 LTS** provisionada conforme a ficha de requisitos.
2. Grupo de segurança (firewall) configurado com **apenas a porta 22/TCP (SSH)** liberada.
3. Terminal comprovando o acesso remoto seguro com chave privada (`ssh -i`) e a desativação da autenticação por senha (`PasswordAuthentication no`).

## Justificativa
Garante a disponibilidade do servidor em ambiente de nuvem e aplica boas práticas de endurecimento (*hardening*) e segurança de rede desde o primeiro acesso.
