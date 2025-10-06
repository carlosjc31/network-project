# Projeto de Redes Corporativas - Empresa TechFuture

![Status](https://img.shields.io/badge/Status-Concluido-green)
![Technology](https://img.shields.io/badge/Tecnologia-CIDR_e_VLANs-blue)
![Security](https://img.shields.io/badge/Seguranca-ACLs_e_Port_Security-red)

## 📖 Sobre o Projeto

Este repositório documenta um projeto acadêmico de infraestrutura de redes, desenvolvido como parte da avaliação do curso de **Tecnologia em Análise e Desenvolvimento de Sistemas** da **Fatec Itu - Dom Amaury Castanho**.

O objetivo foi projetar uma rede de computadores completa, segura, resiliente e escalável para a empresa fictícia **TechFuture**, que está se mudando para uma nova sede e precisa de uma infraestrutura capaz de suportar suas operações e crescimento futuro.

## 🏢 Cenário

A empresa TechFuture está em fase de expansão e irá ocupar uma nova edificação com área de 400 M². O novo espaço é dividido em 5 setores principais: Recepção, Administração, Desenvolvimento, Suporte Técnico e Sala de Reuniões. A nova rede precisa atender às demandas específicas de conectividade cabeada e Wi-Fi de cada um desses setores, considerando uma margem de 30% para crescimento futuro[cite: 230].

## 🛠️ Tecnologias e Conceitos Aplicados

* **Topologia de Rede:** Foi utilizada a **Topologia Estrela Estendida**, com um switch central (Core) conectado a switches de acesso em cada setor. [cite_start]Essa escolha visa otimizar o custo-benefício, facilitar a manutenção e permitir escalabilidade.
* **Subnetting (CIDR):** A rede principal `192.168.0.0/24` foi dividida em sub-redes de tamanhos variáveis utilizando a técnica CIDR (*Classless Inter-Domain Routing*) para otimizar o uso de endereços IP de acordo com a necessidade de cada setor.
* **VLANs (Virtual LANs):** A segmentação da rede em VLANs foi implementada para isolar o tráfego entre os setores, aumentando a segurança e a organização da rede.
* **Roteamento Inter-VLANs:** O roteador principal é responsável por gerenciar a comunicação entre as diferentes VLANs e controlar o acesso à internet.

## 🌐 Estrutura da Rede e Endereçamento IP

A seguir, a tabela detalha o plano de endereçamento IP para cada setor da empresa TechFuture:

| Setor / VLAN      | Endereço de Rede      | Máscara             | Faixa de Hosts Úteis                | Gateway         | Broadcast         | Hosts |
| :---------------- | :-------------------- | :------------------ | :---------------------------------- | :-------------- | :---------------- | :---- |
| **Desenvolvimento** | `192.168.0.0/27`      | `255.255.255.224`   | `192.168.0.2` - `192.168.0.30`      | `192.168.0.1`   | `192.168.0.31`    | 30    |
| **Administração** | `192.168.0.32/27`     | `255.255.255.224`   | `192.168.0.34` - `192.168.0.62`     | `192.168.0.33`  | `192.168.0.63`    | 30    |
| **Suporte Técnico** | `192.168.0.64/28`     | `255.255.255.240`   | `192.168.0.66` - `192.168.0.78`     | `192.168.0.65`  | `192.168.0.79`    | 14    |
| **Recepção** | `192.168.0.80/28`     | `255.255.255.240`   | `192.168.0.82` - `192.168.0.94`     | `192.168.0.81`  | `192.168.0.95`    | 14    |
| **Sala de Reuniões**| `192.168.0.96/28`     | `255.255.255.240`   | `192.168.0.98` - `192.168.0.110`    | `192.168.0.97`  | `192.168.0.111`   | 14    |

## 🔒 Segurança Avançada de Rede

Para garantir a integridade e a confidencialidade dos dados, foram implementadas as seguintes camadas de segurança:

* **Listas de Controle de Acesso (ACLs):** Regras de firewall foram aplicadas no roteador para controlar o tráfego entre as VLANs. Por exemplo, a VLAN de visitantes (Sala de Reuniões) tem acesso apenas à internet, sendo isolada da rede corporativa.
* **Segurança de Portas (Port Security):** Nos switches de acesso, as portas foram configuradas para permitir a conexão de apenas um endereço MAC autorizado, prevenindo a conexão de dispositivos não autorizados. Em caso de violação, a porta é desativada.
* **DHCP Snooping:** Habilitado para mitigar ataques de servidores DHCP falsos, garantindo que apenas o servidor legítimo distribua endereços IP na rede.

## 🔄 Plano de Alta Disponibilidade e Redundância

Para minimizar o tempo de inatividade e garantir a continuidade dos negócios, o projeto inclui:

* **Agregação de Links (LACP):** As conexões entre o switch Core e os switches de acesso dos setores críticos (Desenvolvimento e Administração) utilizam o protocolo LACP (EtherChannel) para somar a largura de banda e fornecer redundância em caso de falha de um dos cabos.
* **Spanning Tree Protocol (RSTP):** O protocolo Rapid Spanning Tree (RSTP) está ativo para prevenir loops de rede, garantindo uma convergência rápida e eficiente em caso de falhas nos links.
* **Gateway Redundante (HSRP - Proposta futura):** Recomenda-se a implementação futura do protocolo HSRP com um segundo roteador para garantir a redundância do gateway de internet, eliminando um ponto único de falha.

## 📊 Gerenciamento e Monitoramento

* **Protocolos de Gerenciamento:** A rede está preparada para ser monitorada via **SNMP**. Os logs dos equipamentos são centralizados em um servidor **Syslog**, e o **NTP** garante a sincronização de horário em todos os dispositivos para análises forenses precisas.
* **Acesso Remoto Seguro:** Toda a gerência dos equipamentos de rede é realizada exclusivamente via **SSH**, com o protocolo Telnet desabilitado para garantir a segurança das credenciais de acesso.

## 🔌 Equipamentos e Cabeamento Estruturado

### Equipamentos Utilizados
* **Roteador Principal (1):** Modelo Router 2811.
* **Switch Central/Core (1):** Modelo Switch 3560.
* **Switches de Acesso (5):** Modelo Switch 2960.
* **Access Points (5):** Modelo Access Point-PT.

### Cabeamento Estruturado e Rede Wi-Fi
* **Cabeamento:** A infraestrutura utiliza cabos padrão **Cat 6**, devidamente identificados em ambas as pontas. A organização no rack principal segue as melhores práticas, com o uso de patch panels para facilitar a manutenção.
* **Rede Wi-Fi:** Foram configurados dois SSIDs:
    * `TechFuture_Corp`: Rede para funcionários com segurança WPA3, integrada à rede interna.
    * `TechFuture_Visitantes`: Rede para visitantes, isolada em uma VLAN própria com acesso direto à internet.

## 🗺️ Planta da Edificação

O projeto inclui uma planta baixa detalhada da edificação, mostrando a distribuição física de todos os equipamentos de rede, pontos de acesso e computadores em cada um dos setores.

## 👤 Autor

* **José Carlos Carneiro** 

---
