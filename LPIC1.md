##### Tópico 101: Arquitetura do Sistema

  ###### 101.1 Gerenciando as configurações de Hardware

   * **/sys**: Armazena informações de dispositivos
   * **/proc**: Processos ativos e recursos de hardware
   * **/dev**: Contém arquivos que identificam os dispositivos de armazenamento, o mecanismo Udev usa um daemon chamado udevd, ele cria e remove dispositivos quando o hardware é adicionado ou removido do computador. Existe também o HAL, que é uma abstração de hardware para descobrir e configurar o mesmo.
   * **modprobe**: Você pode carregar qualquer módulo que foi compilado e instalado em seu kernel, lembre-se que para isso você deve estar com o usuário root.
   * **lsmod**: Usado para ver os módulos que estão carregados no kernel em execução do seu sistema, se você quiser depurar informações sobre um determinado módulo utilize ```modinfo -d <nome_do_módulo>```. Nem todos os módulos contém descrições mas caso tenha e você queira saber qual objeto que representa o módulo utilize o argumento -n.
   * **lspci**: Lista barramentos PCI e os dispositivos conectados a eles, adicione o parâmetro -v para obter mais informações.
   * **lsusb**: Similar ao lspci, mas com enfoque em dispositivos USB.