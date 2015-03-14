Está página serve como referencia ao método atual para compilar programas para serem executados no SOmBRA.

# Tiny C Compiler

Para compilar programas e bibliotecas, é necessário que o [Tiny C Compiler para o SOmBRA](http://projeto-sombra.googlecode.com/files/tcc-sombra.zip) esteja instalado no computador. Atualmente só está disponível uma versão para Windows, mas assim que nos for possível iremos lançar uma versão para sistemas Unix-Like.

## Compilar um Programa

O comando a baixo cria diretamente um executável cujo o nome será `programa.app`.

```
tcc programa.c
```

## Ciar um Objeto

O comando a seguir mostra a forma de como criar um objeto. Neste exemplo o objeto de saída será o ficheiro com o nome `objecto1.o`.

```
tcc -c objecto1.c
```

## Ligar Objectos

De forma a criar um programa mais complexo é necessária a criação de diversos objetos. Para juntar diversos objetos em um executável final, deve-se executar o seguinte comando:

```
tcc -o programa.app objecto1.o ... objectoN.o
```

# Adicionar o novo programa

De forma a adicionar o novo programa à distribuição é necessário copiar o ficheiro `.app` para a pasta /bin do kernel e editar o ficheiro `/bin/boot/grub/menu.lst`, e adicionar a seguinte linha a baixo das outras:

```
module /programa.app
```

Agora basta executar o comando `make -f makeiso`, para gerar uma nova imagem ISO para ser emulada ou executada em um computador.