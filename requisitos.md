# Ficha de Requisitos – Metalúrgica Forja Nova (Equipe 3)

## Integrantes
* Murilo Fernandes Carvalho
* João Gabriel Nogueira
* Mateus Jesus Araújo
* Bruno Ferreira de Almeida Cruz

## Especificações e Justificativas

| Item | Especificação | Justificativa |
| :--- | :--- | :--- |
| **1. CPU** | 2 vCPUs (arquitetura x86_64) | Garante capacidade de processamento suficiente para lidar com o sistema operacional e atender às requisições simultâneas previstas para a carga inicial da aplicação sem gargalos. |
| **2. Memória (RAM)** | 4 GB de memória RAM | Mantém o sistema operacional, os serviços web e o cache em execução com estabilidade, evitando lentidão e o uso excessivo de memória de troca (*swap*) em disco. |
| **3. Sistema Operacional (SO)** | Ubuntu 24.04 LTS | Versão com suporte de longo prazo (*Long Term Support*), garantindo atualizações contínuas de segurança, alta estabilidade, ampla documentação e compatibilidade com ferramentas de servidor. |
| **4. Armazenamento** | 30 GB SSD (armazenamento em bloco / EBS) | Oferece velocidade de leitura e escrita adequada e espaço suficiente para instalar o sistema operacional, os arquivos da aplicação, bancos de dados locais e logs sem risco de esgotamento rápido. |
| **5. Portas de Rede** | Apenas porta 22/TCP (SSH) liberada inicialmente | Aplica o princípio do menor privilégio durante a configuração inicial do servidor, permitindo apenas o acesso administrativo remoto via SSH e reduzindo a superfície de ataque contra invasões antes da publicação do serviço. |
