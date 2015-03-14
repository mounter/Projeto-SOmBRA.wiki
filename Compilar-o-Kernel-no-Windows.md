# Introdução

Esta página descreve o processo de compilação do SOmBRA no sistema operativo Windows. Para compilar no Linux deve consultar esta pagina [aqui](https://github.com/mounter/Projeto-SOmBRA/wiki/Compilar-o-Kernel-no-Linux).

# Ferramentas

 * SDK-SOMBRA - [Parte1](http://projeto-sombra.googlecode.com/files/sdk-sombra.part1.exe) | [Parte 2](http://projeto-sombra.googlecode.com/files/sdk-sombra.part2.rar): Baixar as duas partes e executar sdk-sombra.part1.exe.
 * [Cygwin](http://www.cygwin.com/setup.exe)
 * [CDRTools](http://smithii.com/cdrtools)
 * [Bochs](http://bochs.sf.net): Caso queira emular a imagem ISO.

# Compilar

Faça o clone ou o download da ultima versão do SOmBRA. Após ter feito isso, caso tenha extraído e instalado as ferramentas nos locais apropriados, edite o ficheiro cp.bat, e altere a linha `PATH = C:\sdk-sombra\bin;C:\cdrtools;C:\cygwin\bin;%PATH%` para o local a onde você instalou as ferramentas, feito isso execute o ficheiro `cp.bat`.

Feito isto será compilado o ficheiro `kernel.elf` e gerada uma nova imagem ISO `SOmBRA.iso`, caso queira emular a imagem ISO é só executar o ficheiro `bochsrc.bxrc`.