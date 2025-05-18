# **Objetivo**
Implementar cluster Hyper-V Two-Nodes com S2D (Storage Spaces Direct).

# **Requisitos**
01. Mídia de instalação do Windows Server 2022;
02. Servidor para instalação do Windows Server 2022 com funções do Hyper-V habilitada;

# **Cenário**
No cenário proposto vou utilizar na formação do laboratório:
* Duas máquinas virtuais com Windows Server 2022 Core. Ambas tiveram a exposição do processor do hardware para receber a função do Hyper-V;

PowerShell: `Set-VMProcessor -VMName "FC-NODE01" -ExposeVirtualizationExtensions $true`

**Observaçãos:**
* _Para utilizar o S2D exigem a utilização do Windows Server Datacenter Edition._
* _Usando servidores físicos, os discos devem ser entregues diretamente ao sistema operacional. Não utilizar o RAID do HBA._
