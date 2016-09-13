# Instalação do Cobbler no Ubuntu Server 14.04

Cobbler é um sistema de provisionamento Linux que oferece suporte a instalação de diversos sistemas operacionais em máquinas a partir de uma máquina de controle. As máquinas que serão provisionadas devem ser configuradas para realizar o boot através da rede (PXE).

## Configuração das máquinas alvo (Target)
As máquinas target devem ser configuradas para realizar o boot com prioridade pela rede. Cada máquina possui uma interface de BIOS distinta, mas basta verificar a seção de boot e mudar a ordem de prioridade.

## Instalação do Cobbler no Ubuntu Server

