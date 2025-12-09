# 🐍 Coleção de Scripts Python para Redes e Concorrência

Esta coleção de scripts Python demonstra conceitos de programação de rede, multithreading e comunicação entre processos, utilizando principalmente o módulo `socket`.

## 📂 Estrutura do Projeto e Módulos

O código está dividido em dois módulos principais de funcionalidade:

1.  **Transferência de Arquivos (DFTP/CFTP):** Implementa um protocolo simplificado de transferência de arquivos cliente-servidor, utilizando canais de controle e dados.
2.  **Monitoramento de Sensores (Broadcast UDP):** Demonstra a comunicação entre um monitor central e múltiplos sensores usando *sockets* UDP e mensagens de *broadcast*.

-----

## 1\. 📁 Módulo de Transferência de Arquivos (DFTP/CFTP)

Este módulo implementa um sistema de transferência de arquivos onde o cliente (`ctfp.py` ou `dftp.py`) se conecta ao servidor para gerenciar (listar, criar diretório, iniciar transferência) e usar um segundo *socket* para a transferência real dos dados.

| Arquivo | Descrição Principal |
| :--- | :--- |
| **`ctfp.py`** | **Cliente de Transferência de Arquivos (Upload).** Conecta-se ao servidor, verifica/cria o diretório `TOPSECRET`, e envia um comando ao servidor para iniciar o processo de **upload**. Ele abre um *socket* de dados (`s2`) na porta `9998`, aceita a conexão do servidor e chama a função `Upload()` para transmitir o arquivo. |
| **`dftp.py`** | **Cliente de Download de Arquivos.** Conecta-se ao servidor, permite selecionar um diretório e arquivo remoto (`TOPSECRET`), e envia o comando de **download**. Abre um *socket* de dados (`s2`) na porta `9998`, aceita a conexão do servidor e chama a função `Download()` para receber o arquivo em blocos de 1000 bytes. |

**Detalhes da Transferência:**

  * **Canal de Controle:** Conexão TCP na porta `9999` (usada para enviar comandos como `os.listdir()` ou `upload(file)`).
  * **Canal de Dados:** Conexão TCP na porta `9998` (usada para a transmissão binária real do conteúdo do arquivo).

-----

## 2\. 📁 Módulo de Monitoramento de Sensores (Broadcast UDP)

Este módulo simula um sistema de monitoramento de *broadcast* (mensagens para todos na rede) via UDP, onde sensores se registram em um monitor central e podem ser consultados ou comandados.

| Arquivo | Descrição Principal |
| :--- | :--- |
| **`sensor.py`** | **Componente Sensor.** Implementa um cliente UDP que se registra no Monitor (`REGISTRO ID`) via *broadcast* na porta `9999`. O sensor roda em um *loop*, aguardando comandos do Monitor (e se registra novamente se não receber comandos por 20 segundos). Implementa comandos como `ligar`, `desligar` e `consulta`. |
| **`monitor.py`** | **Monitor Central (Componente Principal).** Inicia a thread `mmonitor.Console()` para comunicação com o Console (via TCP) e então executa o *loop* principal `mmonitor.TrataSensor()` para comunicação com os Sensores (via UDP). Responsável por receber o *broadcast* de registro dos sensores. |
| **`mmonitor.py`** | **Lógica de Back-end do Monitor.** Contém as funções de lógica e gerenciamento de estado: \<ul\>\<li\>`Console()`: Abre um *socket* TCP na porta `8888` para o Console. Recebe comandos, localiza o IP/Porta do Sensor no dicionário `SENSORES` e envia o comando via UDP.\</li\>\<li\>`TrataSensor()`: Recebe mensagens UDP dos Sensores. Trata comandos de `REGISTRO` (adiciona o sensor ao dicionário `SENSORES` e envia `ACKregistro`) e `ESTADO` (imprime e repassa a informação ao Console).\</li\>\</ul\> |

**Detalhes da Comunicação:**

  * **Comunicação Sensor ↔ Monitor:** UDP na porta `9999` (usa *broadcast* para registro).
  * **Comunicação Console ↔ Monitor:** TCP na porta `8888`.
  * **Concorrência:** O `monitor.py` usa `threading` para permitir que o Console e o *loop* de tratamento de Sensores funcionem simultaneamente.

-----

## 🚀 Tecnologias

  * **Linguagem:** Python
  * **Bibliotecas:** `socket`, `sys`, `time`, `os`, `threading`
  * **Protocolos:** TCP e UDP
  * **Conceitos:** Multithreading, Sockets, Broadcast, Transferência de Arquivos (Canais de Controle e Dados)
