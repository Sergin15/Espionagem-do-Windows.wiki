# Espionagem do Windows (11)
![windows 11](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/784834a6-94f0-45ea-8a46-a0f8bb30fc75)

## Apresentação

Olá, este trabalho foi realizado como parte da disciplina de Segurança e Auditoria de Sistemas, ministrada pelo professor [Paulo Henrique de Sousa Barbosa](https://github.com/agenteph), no Instituto Federal de Educação, Ciência e Tecnologia do Maranhão (IFMA) - Campus Imperatriz. O objetivo do trabalho é analisar, em um ambiente virtual, o tráfego gerado pelo Windows 11 durante e depois da instalação.

### Alunos: 

* [Marcus Vinicius Canuto Silva](https://github.com/marcuscanuto)
* [Rodrigo Bezerra Castro Araújo](https://github.com/rodrigocastrro)
* [Sergio Manoel Claudino Leite](https://github.com/Sergin15/)


***
## Sobre o Windows 11
O Windows 11 é a atual e principal versão da família de sistemas operacionais Windows NT, anunciada em 24 de junho de 2021, e desenvolvida pela Microsoft. Com o lançamento em 5 de outubro de 2021, é o sucessor do Windows 10, lançado seis anos antes. O Windows 11 está disponível como uma atualização gratuita do Windows 10, Windows 8.1 e Windows 7 por meio do Windows Update para dispositivos compatíveis

## Metodologia
Para realização do trabalho utilizamos o software de virtualização [Virtualbox](https://www.virtualbox.org/wiki/VirtualBox) em uma máquina Windows.

Fizemos o Download do Windows 11 no [Site Oficial da Micorsoft](https://www.microsoft.com/pt-br/software-download/windows11), e após isso foi feita a instalação na VW Virtualbox. Se você está perdido até aqui seguem abaixo dois tutoriais que podem ajudar.
> [Como criar uma máquina virtual no Virtualbox](https://tecnoblog.net/responde/como-criar-uma-maquina-virtual-virtualbox/)

> [Como instalar o Windows 11 no Virtualbox](https://simplificandoredes.com/instalar-o-windows-11-em-virtualbox/)

Foi realizada a captura de pacotes durante de cerca de 60 minutos (durante e depois da instalação), para isso utilizamos a ferramenta Wireshark.
No arquivo gerado pôde-se observar alguns pontos importantes, como:
* **A quantidade de tráfego gerado:**
* **A quantidade de Hosts de destino:**
* **Host e/ou IP mais usado como destino:**
* **Serviços de destino Host:**

***
## Conclusão