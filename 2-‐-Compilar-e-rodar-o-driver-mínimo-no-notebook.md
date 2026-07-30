Welcome to the Equipe-5---projeto-hands-on-linux wiki!

Nesta etapa do projeto, realizamos o processo de remoção do driver padrão da interface USB do ESP32, identificação dos periféricos, compilação do módulo do kernel customizado e sua inserção no sistema.




**1-Descreva quais comandos de terminal você usou para descarregar o driver padrão do ESP32:**

Resposta: Comando (sudo rmmod cd210x)






**2-Descreva brevemente quais comandos de terminal foram necessários para encontrar os ids do smartlamp**

Resposta: modinfo probe.ko | grep alias



<img width="913" height="57" alt="IDs_driver_smarlamp" src="https://github.com/user-attachments/assets/0188262d-741f-4be5-acfb-35faff9cb9f1" />


Obs: Comando é dentro da pasta do projeto


**3-Listando os dispositivos USB (com o esp32 conectado) digite: lsusb, o esp32 está na 4ª linha**


<img width="907" height="115" alt="Listando_disp_ubb_conectados" src="https://github.com/user-attachments/assets/5aa01c5c-468b-48ce-9d65-28a10e9eb5ef" />



**4-Compilando o driver minimo, o comando **make** tem que ser dentro da pasta do kernel**



<img width="909" height="397" alt="Compilação_após_correções" src="https://github.com/user-attachments/assets/db0ed5f2-09c2-4279-838b-a5d81988dd7d" />






**5-Inserindo Driver mininmo no kernel**




<img width="921" height="64" alt="Inserindo_driver_no_kernel" src="https://github.com/user-attachments/assets/3a38c513-3bce-4009-90fc-4cff0ad79043" />







**6-Driver padrão na blacklist (Se não pôr, ele fica dando conflito com o driver smartlamp)**


<img width="1261" height="527" alt="Drive_padrão_inserido_na_blacklist" src="https://github.com/user-attachments/assets/7c0f39a0-ddf5-4680-a8b2-b8bc26062740" />




**7-Verificar se driver minimo está carregando e rodando.**


<img width="912" height="76" alt="Verificar_se_driver_customizado_está_carregando" src="https://github.com/user-attachments/assets/64ae7266-c8bb-47ca-94b3-be769e9778b2" />


<img width="840" height="188" alt="Compilando_e_rodando_driver_minimo" src="https://github.com/user-attachments/assets/4710acb6-b7cc-46ae-ad68-37377347536a" />












**Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)**

Jhonathas e Thales: Módulo e Execução: Compilação do módulo do kernel customizado, remoção/inserção de módulos no sistema e execução dos comandos de teste via terminal (rmmod, insmod, dmesg).

Elizeu e Kevs: Configuração e Diagnóstico: Identificação dos aliases/IDs do Smartlamp via modinfo, configuração da blacklist do driver conflitante e validação dos dispositivos no barramento USB (lsusb).

Abel e Jackeline: Suporte e Documentação: Resolução de erros no processo de build do kernel, auxílio no fluxo do Makefile e estruturação da documentação e evidências para a Wiki.