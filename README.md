# Provisionamento de Diretórios, Grupos e Usuários no Linux:

Este script automatiza a criação de diretórios, grupos, usuários e permissões em um ambiente Linux, facilitando a configuração inicial de uma estrutura organizacional básica. Ele é voltado para administradores que desejam padronizar rapidamente um ambiente multiusuário com controle de acesso.

______________________________________________________________________________________

# Funcionalidades

### O script realiza automaticamente:

#### Criação de diretórios:
- /publico
- /adm
- /ven
- /sec

#### Criação de grupos:
- GRP_ADM
- GRP_VEN
- GRP_SEC

#### Criação de usuários com diretório home, shell bash e senha padrão:
- Grupo ADM: carlos, maria, joao
- Grupo VEN: debora, sebastiana, roberto
- Grupo SEC: josefina, amanda, rogerio

#### Atribuição correta de permissões e donos dos diretórios, garantindo que:
somente membros dos grupos ADM, VEN e SEC tenham acesso às suas respectivas pastas;

_______________________________________________________________________________________

#### O diretório /publico seja aberto a todos os usuários como segue abaixo na tabela:


| Diretório  | Grupo Responsável | Permissão           |
| ---------- | ----------------- | ------------------- |
| `/publico` | —                 | 777 (acesso total)  |
| `/adm`     | GRP_ADM           | 770 (somente grupo) |
| `/ven`     | GRP_VEN           | 770 (somente grupo) |
| `/sec`     | GRP_SEC           | 770 (somente grupo) |

Essa configuração garante isolamento entre setores e um espaço compartilhado para todos.

________________________________________________________________________________________

# Como Executar:

### 1. Salve o script com extensão .sh, por exemplo:

setup_infra.sh

### 2. Dê permissão de execução:

chmod +x setup_infra.sh

### 3. Execute como root/Administrador:

sudo ./setup_infra.sh

_*O script exige privilégios administrativos, já que manipula diretórios do sistema, criação de usuários e grupos.*_

_________________________________________________________________________________________

# Observações Importantes

- A senha padrão definida é "Senha123" e é gerada via openssl passwd. Recomenda-se alterá-la após a criação.

- Transporte e manipulação de senhas em texto simples sempre envolve risco; use esse script somente em ambientes controlados.

- A estrutura criada é básica e pode ser adaptada conforme regras internas de segurança.

_________________________________________________________________________________________







