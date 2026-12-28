# Funcionamento do gerenciamento de dados

Os dados meteorológicos serão gerados pela estação. 
Como o ESP32 não pode armazenar grandes volumes de dados, ele deve enviá-los a um receptor (composto também de um ESP32, mas com conexão WI-FI), 
que retransmitirá os dados para um dispositivo conectado à internet. No primeiro momento, haverá foco na transmissão entre emissor e receptor.

## Transmissão de dados entre emissor-receptor

<div align="center"> Figura 1 </div>
</p>
<p align="center">
  <img src="imagens/emissor_receptor_data_hora.png" width="1000">
</p>
<div align="center"> Fonte: Elaborada pelo autor, 2026.
