# Análise de Ataques de Força Bruta com Medusa e Kali Linux

## 1. Introdução

Este projeto tem como objetivo compreender e demonstrar, em ambiente controlado, o funcionamento dos ataques de força bruta (*Brute Force*), utilizando o Kali Linux e a ferramenta Medusa.

Os ataques de força bruta consistem em realizar múltiplas tentativas de autenticação, utilizando diferentes combinações de usuários e senhas, com o objetivo de identificar credenciais válidas. Essa técnica evidencia os riscos associados ao uso de senhas fracas, previsíveis ou reutilizadas.

A atividade também aborda a importância dos testes de segurança ofensiva como ferramenta de identificação de vulnerabilidades e fortalecimento de mecanismos de proteção.

## 2. Objetivos

- Compreender o funcionamento dos ataques de força bruta e *Password Spraying*.
- Conhecer a utilização da ferramenta Medusa no Kali Linux.
- Explorar vulnerabilidades em serviços de autenticação FTP, SMB e aplicações Web.
- Entender o processo de identificação e validação de credenciais em ambientes de teste.
- Identificar riscos relacionados a políticas inadequadas de senhas.
- Conhecer medidas de prevenção e mitigação contra tentativas não autorizadas de acesso.

## 3. Ferramentas e tecnologias

- **Kali Linux:** distribuição Linux voltada para testes de segurança da informação, auditoria e análise de vulnerabilidades.
- **Medusa:** ferramenta utilizada para realizar testes automatizados de autenticação em diferentes serviços e protocolos.
- **Metasploitable 2:** máquina virtual intencionalmente vulnerável, utilizada para estudos práticos de segurança.
- **DVWA (Damn Vulnerable Web Application):** aplicação Web desenvolvida para fins educacionais, permitindo estudar vulnerabilidades comuns em aplicações Web.
- **VirtualBox:** software de virtualização utilizado para criar e executar os ambientes de laboratório.

## 4. Cenários de estudo

O projeto contempla três cenários principais:

- **FTP:** estudo de tentativas automatizadas de autenticação e identificação de possíveis fragilidades nas credenciais.
- **DVWA:** análise de mecanismos de autenticação em formulários Web e compreensão dos riscos de tentativas repetitivas de login.
- **SMB:** estudo de enumeração de usuários e da técnica de *Password Spraying*, que consiste em testar uma senha comum contra diferentes contas.

## 5. Ambiente de laboratório

A proposta de implementação utiliza duas máquinas virtuais:

- **Kali Linux:** máquina utilizada para executar as ferramentas de auditoria.
- **Metasploitable 2:** ambiente vulnerável utilizado como alvo de testes.

A comunicação entre as máquinas será realizada por meio de uma rede isolada (*Host-Only*), restringindo os testes ao ambiente de laboratório.

## 6. Segurança e medidas de mitigação

Além de compreender as técnicas utilizadas nos ataques, é fundamental conhecer as medidas necessárias para reduzir os riscos:

- Implementação de políticas de senhas fortes e exclusivas.
- Utilização de autenticação multifator (MFA).
- Limitação de tentativas consecutivas de autenticação.
- Bloqueio temporário ou mecanismos de proteção contra tentativas automatizadas.
- Monitoramento de logs e identificação de comportamentos suspeitos.
- Desativação de contas e serviços desnecessários.
- Atualização constante dos sistemas e serviços.
- Aplicação de políticas adequadas de controle de acesso.

## 7. Considerações finais

O desenvolvimento deste projeto proporciona uma visão prática sobre algumas das técnicas utilizadas em testes de segurança da informação, permitindo compreender como vulnerabilidades nos mecanismos de autenticação podem comprometer sistemas e informações.

Mais do que conhecer ferramentas de exploração, considero importante compreender o funcionamento das vulnerabilidades, identificar seus riscos e estudar estratégias para preveni-las.

A atividade reforça a importância da integração entre segurança ofensiva (*Red Team*) e segurança defensiva (*Blue Team*), contribuindo para uma formação mais abrangente em cibersegurança.

## 8. Uso ético

Todos os testes práticos devem ser realizados exclusivamente em ambientes próprios, isolados e autorizados, respeitando os princípios éticos da segurança da informação.

---

**Status do projeto:** documento inicial de planejamento e fundamentação. Os procedimentos executados, comandos, capturas de tela e resultados deverão ser acrescentados após a realização dos testes no laboratório.
