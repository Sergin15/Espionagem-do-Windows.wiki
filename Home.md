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
O Windows 11 é a atual e principal versão da família de sistemas operacionais Windows NT, anunciada em 24 de junho de 2021, e desenvolvida pela Microsoft. Com o lançamento em 5 de outubro de 2021, é o sucessor do Windows 10, lançado seis anos antes. O Windows 11 está disponível como uma atualização gratuita do Windows 10, Windows 8.1 e Windows 7 por meio do Windows Update para dispositivos compatíveis. 
Abaixo se tem a versão do Windows que utilizamos.

![WhatsApp Image 2023-10-16 at 20 12 31](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/f215f973-b623-4a5a-a51e-73bf71400d64)


## Metodologia
Para realização do trabalho utilizamos o software de virtualização [Virtualbox](https://www.virtualbox.org/wiki/VirtualBox) em uma máquina Windows.

Fizemos o Download do Windows 11 no [Site Oficial da Micorsoft](https://www.microsoft.com/pt-br/software-download/windows11), e após isso foi feita a instalação na VW Virtualbox. Se você está perdido até aqui seguem abaixo dois tutoriais que podem ajudar.
> [Como criar uma máquina virtual no Virtualbox](https://tecnoblog.net/responde/como-criar-uma-maquina-virtual-virtualbox/)

> [Como instalar o Windows 11 no Virtualbox](https://simplificandoredes.com/instalar-o-windows-11-em-virtualbox/)

***

### Análise
Foi realizada a captura de pacotes durante de cerca de 60 minutos (durante e depois da instalação), para isso utilizamos a ferramenta Wireshark. Caso você queira analisar o arquivo completo, pode baixá-lo através do link: [Clique aqui para fazer o Download](https://drive.google.com/file/d/17W2MWozlKlZV8-GY02lWO5p4AZnhpy8m/view?usp=sharing)

No arquivo gerado pôde-se observar alguns pontos importantes, como:
* **A quantidade de tráfego gerado:**

![tamanho do arquivo](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/e2a04860-bf36-4f2b-a4f0-96d7d6c88a67)

Acima temos o tamanho do arquivo gerado.

***

![time](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/df0aec0e-2aaf-45dc-bc46-72c014d953f5)

![estatisticas](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/4add7a32-458c-4605-b06b-24c758a7272d)

Aqui temos o tempo e as estatísticas gerais geradas pelo Wireshark, respectivamente.

* **A quantidade de Hosts de destino:**

![ips visitadas](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/5c74879e-4131-4909-9497-701f2687a94c)

* **Host e/ou IP mais usado como destino:**

![ip mais visitados](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/2b7c6f09-dbe7-4c87-b831-42840d53b661)

* **Serviços de destino Host:**

Na imagem anterior podemos observar que os 2 IPs mais visitados são reservados para redes privadas (como LANs privadas, redes internas, etc.). Portanto, 192.168.2.101 e 192.168.2.107 não possuem localização física atribuída.

Já o terceiro IP refere-se à imagem abaixo.

![terceiro mais visitado](https://github.com/Sergin15/Espionagem-do-Windows/assets/124715236/47902d90-1740-4b43-81f7-9e6d16276d94)


***
## Conclusão

A análise do arquivo de captura contendo mais de meio milhão de pacotes no Wireshark demonstra a complexidade e a riqueza de informações que podem ser obtidas ao monitorar o tráfego de rede. Esses dados capturados são valiosos para diagnosticar problemas de rede, melhorar a segurança cibernética e compreender o funcionamento de dispositivos e aplicativos em uma rede. A capacidade do Wireshark de registrar tantos pacotes e oferecer recursos de filtragem e análise torna-o uma ferramenta poderosa para profissionais de rede e segurança, permitindo que eles extraiam insights significativos a partir de enormes volumes de informações