# Introdução

As chamadas de sistema (ou System Calls) são a forma pela qual os processos podem se comunicar com o kernel a fim de obter recursos ou executar uma determinada ação que apenas pode ser executada pelo kernel.

No SOmBRA as chamadas de sistema devem ser executadas pela interrupção 0x30 (int 0x30) e os parâmetros são enviados através dos registos do CPU (como ocorre no MS-DOS).

# Lista de Chamadas

A baixo estão listadas as lista de chamas implementadas pelo SOmBRA e os valores que cada registo deve conter.

Por padrão o o registo eax deverá conter o valor que equivale a um identificador da chamada e que podem possuir os seguintes valores:

```
# Manipulação de arquivos
SYSCALL_OPEN		100
SYSCALL_CLOSE		101
SYSCALL_READ		102
SYSCALL_WRITE		103
SYSCALL_SELECT		104

# Manipulação do console
SYSCALL_GOTOXY		200
SYSCALL_CLEAR		201
SYSCALL_SETCOLOR	202
SYSCALL_GETXY		203

# Manipulação de tempo
SYSCALL_GETTIME		300
SYSCALL_GETDAY		301
SYSCALL_SLEEP		302

# Manipulação de executáveis
SYSCALL_GETPID		400
SYSCALL_EXEC		401
SYSCALL_EXIT		402
SYSCALL_GETPPID		403
SYSCALL_WAIT4PID	404
SYSCALL_PROCESS		405
SYSCALL_EXECLIST	406
SYSCALL_EXECID		407
SYSCALL_EXECP		408

# Mostra a versão do sistema
SYSCALL_VERSION		600

# Controle de dispositivos PCI
SYSCALL_PCICOUNT	700
SYSCALL_PCIDEV		701

SYSCALL                 int 0x30
```

*ATENÇÃO*: Está lista poderá ver seus valores alterados conforme o amadurecimento do sistema. Após a versão 1 elas nunca mais serão alteradas!

Para cada uma das chamadas de sistema os registos deverão ter os valores apropriados, abaixo pode se conferir cada um desses valores:

## SYSCALL_OPEN

**Descrição**: Faz a abertura de um ficheiro apontado por PATH.

```
eax = SYSCALL_OPEN
ebx = path         # Apontador para a string com o caminho para o ficheiro, terminada por '\0'
ecx = access       # Tipo de acesso ao ficheiro ( ecx = 0 ) | Ainda não usado
SYSCALL
$ID = eax          # Agora eax possui o ID do recurso para o ficheiro!
```

## SYSCALL_CLOSE

**Descrição**: Fecha um ficheiro identificado pelo ID do recurso.

```
eax = SYSCALL_CLOSE
ebx = ID           # ID do recurso
SYSCALL
```

## SYSCALL_READ

**Descrição**: Faz a leitura de dados de um ficheiro.

```
eax = SYSCALL_READ
ebx = buffer       # Apontador para onde serão enviados os dados
ecx = length       # Quantos bytes serão lidos
edx = ID           # ID do recurso
SYSCALL
$readed = eax      # Quantos bytes foram realmente lidos
```

## SYSCALL_WRITE

**Descrição**: Faz a escrita de dados para um ficheiro.

```
eax = SYSCALL_WRITE
ebx = buffer       # Apontador de onde serão enviados os dados
ecx = length       # Quantos bytes serão enviados
edx = ID           # ID do recurso
SYSCALL
$writed = eax      # Quantos bytes foram realmente escritos
```

## SYSCALL_SELECT

**Descrição**: Altera o modo de um ficheiro.

*Estado*: Ainda não foi implementado.

```
eax = SYSCALL_SELECT
ebx = timeout      # Tempo máximo para leitura/escrita
ecx = access       # Modo de acesso
edx = ID           # ID do recurso
SYSCALL
$ok = eax          # Ação concluída?
```

## SYSCALL_GOTOXY

**Descrição**: Altera a posição do cursor na consola.

```
eax = SYSCALL_GOTOXY
ebx = ID           # ID do recurso de video
ecx = pos          # Posição do cursor (modo linear)
SYSCALL
```

## SYSCALL_CLEAR

**Descrição**: Apaga todo o conteúdo da consola.

```
eax = SYSCALL_CLEAR
ebx = ID           # ID do recurso de video
SYSCALL
```

## SYSCALL_SETCOLOR

**Descrição**: Altera as cores do texto e do fundo da consola.

```
eax = SYSCALL_SETCOLOR
ebx = ID           # ID do recurso de video
ecx = text         # Cor do texto (0..15)
edx = background   # Cor do fundo (0..15)
SYSCALL
```

## SYSCALL_GETXY

**Descrição**: Retorna a posição atual do cursor na consola.

```
eax = SYSCALL_GETXY
ebx = ID           # ID do recurso de video
SYSCALL
$pos = eax         # Posição do cursor (modo linear)
```

## SYSCALL_GETTIME

**Descrição**: Retorna o tempo do sistema.

```
eax = SYSCALL_GETTIME
SYSCALL
$time = eax         # Tempo do sistema (h:m:s)
```

## SYSCALL_GETDAY

**Descrição**: Retorna a data do sistema.

```
eax = SYSCALL_GETDAY
SYSCALL
$date = eax         # Data do sistema (d:m:y)
```

## SYSCALL_SLEEP

**Descrição**: Coloca um processo em um estado adormecido.

**Estado**: Ainda não implementado.

```
eax = SYSCALL_SLEEP
ebx = ID       # Identificador do processo.
SYSCALL
```
## SYSCALL_GETPID

**Descrição**: Retorna o id do processo (PID).

```
eax = SYSCALL_GETPID
SYSCALL
$pid = eax          # PID do processo
```

## SYSCALL_EXIT

**Descrição**: Termina a execução do processo atual.

```
eax = SYSCALL_EXIT
ebx = estado        # Estado da saída (0 = OK)
SYSCALL
```

## SYSCALL_GETPPID

**Descrição**: Retorna o PID do processo pai.

```
eax = SYSCALL_GETPPID
SYSCALL
$pid = eax          # PID do processo pai
```

## SYSCALL_WAIT4PID

**Descrição**: Espera que um dado processo filho finalise.

```
eax = SYSCALL_WAIT4PID
ebx = PID           # PID do processo filho
SYSCALL
$exit = eax         # Estado do processo ao terminar
```

## SYSCALL_PROCESS

**Descrição**: Preenche uma estrutura de dados sobre os processos. Ver programa [http://code.google.com/p/projeto-sombra/source/browse/trunk/progr/gt.c gt].

```
eax = SYSCALL_PROCESS
ebx = estrutura     # Apontador para a estrutura
ecx = num           # Numero de processos para listar
SYSCALL
$total = eax        # Total de processos listados
```

## SYSCALL_EXECLIST

**Descrição**: Retorna lista de nome dos processos que podem ser executados.

**Estado**: Função interna ao shell. Recomendado não usar.

```
eax = SYSCALL_EXECLIST
ebx = name          # Apontador para string
ecx = id            # Numero do processo na lista
SYSCALL
$total = eax        # Total de processos que podem ser executados
```

## SYSCALL_EXECP

**Descrição**: Executa um processo pelo seu nome, parâmetros e variáveis de ambiente.

```
eax = SYSCALL_EXECID
ebx = name         # Apontador para a string, terminada em '\0'
ecx = argp         # Apontador para o vetor de apontadores de strings, 
                   # a ultima posição do vetor deverá ser nula
edx = envp         # O mesmo que o argp, só que para variáveis de ambiente.
SYSCALL
$pid = eax         # PID do novo processo
```

## SYSCALL_VERSION

**Descrição**: Mostra a mensagem com a versão do sistema.

*Estado*: Inutilizado. Usado somente no Shell.

```
eax = SYSCALL_VERSION
SYSCALL
```

## SYSCALL_PCICOUNT

**Descrição**: Quantidade de dispositivos PCI do sistema. Ver programa lspci.

```
eax = SYSCALL_PCICOUNT
SYSCALL
$count = eax
```

## SYSCALL_PCIDEV

**Descrição**: Preenche estrutura de dados com informações sobre os dispositivos PCI. Ver programa lspci.

```
eax = SYSCALL_PCIDEV
ebx = estrutura   # Apontador da estrutura de informação
ecx = id          # ID do dispositivo
SYSCALL
$count = eax
```

# Conclusão

Por enquanto essa são a lista das chamadas de sistema que podem ser encontradas no atual kernel, para uma lista mais atualiza é melhor verificar a última versão da stdlib.