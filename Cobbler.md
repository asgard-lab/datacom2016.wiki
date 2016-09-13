# Instalação do Cobbler no Ubuntu Server 14.04

Cobbler é um servidor de instalações Linux que permite rápida configuração de ambientes de instalação através da rede. Ele junta e automatiza muitas tarefas associadas ao Linux então você não precisa passar por vários comandos e aplicações quando está instanciando novos sistemas operacionais, e em alguns casos, modificar sistemas existentes. Cobbler pode ajudar com provisionamento, gerenciamento DNS e DHCP, atualizações de pacotes, gerenciamento de energia e muito mais. [[Cobbler|http://cobbler.github.io/]]

## Configuração das máquinas alvo (Target)
As máquinas target devem ser configuradas, através da BIOS, para realizar o boot com prioridade pela rede. Cada máquina possui uma interface de BIOS distinta, mas basta verificar a seção de boot e mudar a ordem de prioridade.

## Configuração da máquina de deploy
O ubuntu server 14.04 deve ser instalado na máquina de deploy. 

## Instalação do Cobbler na máquina de deploy
Instalar os pacotes necessários:  
    `apt-get install cobbler dhcp3-server`





