##### Tópico 101: Arquitetura do Sistema

  ###### 101.1 Gerenciando as configurações de Hardware

## **/sys ou sysfs**:

**O que é:**
Comumente este diretório ou sistema de arquivo ram-based pode ser chamado como o "controle do sistema", é aqui que através de syscalls você consegue manipular as chamadas diretas ao kernel, alguns arquivos são só para leitura(read-only) mas há também a possibilidade de escrita, vale ressaltar que aqui controlamos/visualizamos:

    1. Dispositivos de Armazenamento
    2. Bluetooth
    3. Framebuffer
    4. Núcleos do Processador
    5. Dispositivos de Internet

Então generalizando o "diretório", ele gerencia as informações de dispositivos conectados ao seu computador.

**Usando o sysfs**
Esse diretório passa a existir quando na configuração do Kernel a variável CONFIG_SYSFS é ativada, você pode fazer o uso através de: ```$mount -t sysfs sysfs /sys```. Lembre-se que se estiver lendo isso direto do seu pc esse diretório e funcionalidade obviamente já estão ativas.

**Criação do Diretório**
   Para entender como o sysfs funciona temos que ter conhecimento de como a infraestrutura Kobjects funciona, mas explicar sobre isso faria com que o post ficasse complexo demais, então para os curiosos de plantão se quiser pesquisar sobre _#diy_. Obs: adicionaremos uma explicação mais depurada em atualizações futuras.

## **/proc ou procfs**
**O que é:**
Aqui se trata de mais um VFS(sigla em inglês que significa Sistema de Arquivo Virtual), ele guarda informações sobre os processos do sistema desde o seu boot. Execute um ```$ls /proc``` para se familirizar com os arquivos contido nesse VFS, repare que há pastas nomeadas com números, cada número representa um PID(Identificação do Processo, isso será explicado em algum outro momento), os comando como o lsmod, lspci e derivados fazem algo similar a: ```$cat /proc/modules``` ou ```$cat /proc/pci```. É óbivo que as ferramentas lspci e outras demais tem uma média de 1K de linhas de código ou até mais, porém exemplificando a sua aplicação de maneira genérica eles inspecionam o diretório /proc.

   * **/dev**: Contém arquivos que identificam os dispositivos de armazenamento, o mecanismo Udev usa um daemon chamado udevd, ele cria e remove dispositivos quando o hardware é adicionado ou removido do computador. Existe também o HAL, que é uma abstração de hardware para descobrir e configurar o mesmo.
   * **modprobe**: Você pode carregar qualquer módulo que foi compilado e instalado em seu kernel, lembre-se que para isso você deve estar com o usuário root.
   * **lsmod**: Usado para ver os módulos que estão carregados no kernel em execução do seu sistema, se você quiser depurar informações sobre um determinado módulo utilize ```modinfo -d <nome_do_módulo>```. Nem todos os módulos contém descrições mas caso tenha e você queira saber qual objeto que representa o módulo utilize o argumento -n.
   * **lspci**: Lista barramentos PCI e os dispositivos conectados a eles, adicione o parâmetro -v para obter mais informações.
   * **lsusb**: Similar ao lspci, mas com enfoque em dispositivos USB.
