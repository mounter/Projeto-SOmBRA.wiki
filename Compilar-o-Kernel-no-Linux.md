Nesta página é explicado como deve ser feita a compilação do SOmBRA no sistema operativo Linux.

Primeiro passo é ter o GCC e as bibliotecas de desenvolvimento instaladas no sistema. Este passo não será abordado uma vez que é simple e difere para cada tipo de distribuição. Depois disso faça o clone ou o download do codigo fonte do SOmBRA para uma localização à escolha na sua maquina e depois execute o comando a baixo.

```
make CC=gcc LD=ld AR=ar
```

De forma a gerar uma nova imagem `.ISO` deve-se executar o comando `make -f makeiso`, este ficheiro pode ser executado diretamente num computador ou emulado com recurso a um sistema de virtualização.