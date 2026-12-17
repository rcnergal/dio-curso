# DIO - Auditoria de Autenticação com Kali Linux e Medusa

Repositório desenvolvido para fins de estudo, como parte do desafio prático

O objetivo é estudar técnicas de força bruta (*Brute Force*) em ambientes controlados, utilizando Kali Linux, Medusa, Nmap e aplicações intencionalmente vulneráveis.




1. Configuração do ambiente

Para a realização dos testes, foram utilizadas duas máquinas virtuais no VMware:

| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina vulnerável (alvo) |

**Configuração de rede:**
- Adaptador de rede: Host-Only.
- Comunicação isolada entre as máquinas virtuais.
- Endereços IP identificados através do comando `ifconfig`.

A utilização da rede Host-Only permite que as máquinas virtuais se comuniquem sem expor diretamente os serviços vulneráveis à rede externa.




2. Reconhecimento com Nmap

O primeiro passo foi realizar o reconhecimento do ambiente, identificando as portas e os serviços disponíveis na máquina Metasploitable 2.

### 2.1. Varredura inicial

Comando utilizado:

```bash
nmap -v IP_DO_METASPLOITABLE
```

**Objetivo:**
- Identificar portas abertas.
- Verificar serviços disponíveis.
- Obter uma visão inicial da superfície de exposição do alvo.



2.2. Verificação de portas específicas

Foi realizada uma verificação adicional utilizando:

```bash
nmap -v -sU IP_DO_METASPLOITABLE -p 21
```

O parâmetro `-sU` realiza uma varredura UDP, enquanto `-p 21` especifica a porta analisada.

Também foram utilizados os seguintes comandos:

```bash
nmap -sV -p 21,22,80,445 IP_DO_METASPLOITABLE
```

```bash
nmap -v -sU IP_DO_METASPLOITABLE -p 21,22,23,445,3306
```

**Objetivos:**
- `-sV`: identificar versões dos serviços.
- `-p`: especificar as portas que serão analisadas.
- `-sU`: verificar serviços que utilizam UDP.
- `-v`: apresentar informações adicionais durante a execução.

Essa etapa permitiu identificar os serviços disponíveis e selecionar o FTP como primeiro alvo para os testes de autenticação.




3. Ataque de força bruta em FTP

Após identificar o serviço FTP na porta 21, foi iniciado o teste de autenticação utilizando a ferramenta Medusa.

### 3.1. Criação das Wordlists

Foram criados dois arquivos de texto:

- `users.txt`: contendo nomes de usuários comuns.
- `pass.txt`: contendo senhas comuns.

Esses arquivos foram utilizados como listas de possíveis credenciais durante os testes.



3.2. Execução do Medusa

Comando utilizado:

```bash
medusa -h IP_DO_METASPLOITABLE -U users.txt -P pass.txt -M ftp -t 5
```

**Explicação dos parâmetros:**


| `-h` | Define o endereço IP do alvo. |
| `-U` | Especifica o arquivo contendo os usuários. |
| `-P` | Especifica o arquivo contendo as senhas. |
| `-M ftp` | Seleciona o módulo FTP. |
| `-t 5` | Define até cinco tentativas paralelas de autenticação, conforme o funcionamento do módulo. |



3.3. Resultado

O teste foi executado com sucesso, e o Medusa identificou uma combinação válida de usuário e senha, permitindo a autenticação no serviço FTP do ambiente Metasploitable 2.

**Conclusão do cenário:**

O teste demonstrou como credenciais fracas podem comprometer serviços de autenticação, permitindo acesso não autorizado quando não existem mecanismos adequados de proteção.






4. Ataque de força bruta em aplicação Web (DVWA)

O segundo cenário envolveu a aplicação DVWA (*Damn Vulnerable Web Application*), utilizada para estudar vulnerabilidades comuns em aplicações web.



4.1. Análise do formulário de autenticação

Inicialmente, foi realizada uma inspeção da página de login do DVWA utilizando as ferramentas de desenvolvedor do navegador.

O objetivo foi identificar:
- O endereço da página responsável pela autenticação.
- Os parâmetros enviados pelo formulário.
- Os campos utilizados para usuário e senha.
- A mensagem apresentada quando ocorre uma tentativa de autenticação inválida.

Essa análise permitiu compreender a estrutura da requisição HTTP utilizada pelo formulário.



4.2. Configuração do Medusa

Após identificar os parâmetros do formulário, foi configurado o módulo HTTP do Medusa para realizar os testes de autenticação no ambiente controlado.

O procedimento envolveu a identificação dos seguintes elementos:


| Página de autenticação | `/dvwa/login.php` |
| Campo de usuário | `username` |
| Campo de senha | `password` |
| Botão de login | `Login` |
| Mensagem de falha | `Login failed` |

A identificação da mensagem de falha é importante para que a ferramenta consiga distinguir respostas de autenticação inválida das respostas que indicam sucesso.



4.3. Resultado

O Medusa foi utilizado para automatizar as tentativas de autenticação no formulário do DVWA, empregando as wordlists criadas anteriormente.

O teste demonstrou como aplicações web podem estar suscetíveis a tentativas automatizadas de descoberta de credenciais quando não possuem mecanismos adequados de proteção.




5. Considerações sobre os testes

Durante a atividade, foram explorados conceitos importantes de reconhecimento de serviços e auditoria de autenticação.

As principais ferramentas utilizadas foram:

| Kali Linux | Ambiente de auditoria de segurança. |
| VMware | Virtualização das máquinas. |
| Nmap | Reconhecimento de portas e serviços. |
| Medusa | Testes automatizados de autenticação. |
| DVWA | Ambiente vulnerável para testes web. |
| Metasploitable 2 | Sistema intencionalmente vulnerável. |



6. Medidas de prevenção

Com base nos cenários estudados, algumas medidas de segurança são recomendadas:

- Utilizar senhas fortes e exclusivas.
- Implementar limitação de tentativas de autenticação.
- Monitorar tentativas repetidas de login.
- Implementar autenticação multifator (MFA), quando disponível.
- Desabilitar serviços desnecessários.
- Preferir protocolos seguros, como SFTP em substituição ao FTP tradicional.
- Implementar mecanismos de proteção contra automação em formulários web.

Conclusão

A atividade proporcionou uma experiência prática com ferramentas utilizadas em auditorias de segurança, permitindo compreender melhor o funcionamento de ataques de força bruta e a importância da análise de serviços expostos.

A utilização do Nmap permitiu realizar o reconhecimento inicial do ambiente, enquanto o Medusa possibilitou testar a resistência dos mecanismos de autenticação nos serviços FTP e HTTP.

O laboratório também demonstrou a importância de ambientes controlados para o aprendizado de técnicas ofensivas e para a compreensão das medidas necessárias para proteger sistemas contra esse tipo de ameaça.
