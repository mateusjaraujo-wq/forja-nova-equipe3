# 5 Comandos de Administração Linux

## Evidência e Explicação dos Comandos

1. **`lsb_release -a`**
   * **Função:** Exibe informações detalhadas sobre a distribuição Linux instalada (verificando o Ubuntu 24.04 LTS).
2. **`nproc`**
   * **Função:** Mostra a quantidade de núcleos de processamento (vCPUs) disponíveis no servidor.
3. **`free -h`**
   * **Função:** Exibe o consumo e a disponibilidade da memória RAM e da memória de troca (*swap*) em formato legível.
4. **`df -h`**
   * **Função:** Lista o espaço em disco utilizado e disponível nas partições e sistemas de arquivos montados.
5. **`ss -tuln`**
   * **Função:** Lista todas as portas de rede TCP e UDP abertas e em escuta no servidor, permitindo auditar se apenas os serviços autorizados (como a porta 22 do SSH) estão expostos.

## Justificativa
Permite auditar rapidamente os recursos computacionais, o armazenamento e a superfície de rede do servidor Linux após a inicialização.
