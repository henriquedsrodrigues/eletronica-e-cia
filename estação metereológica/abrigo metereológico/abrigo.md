# Abrigo metreológico

<div align="center"> Figura 4 </div>
</p>
<p align="center">
  <img src="../imagens/escudo_montado.png" width="500">
</p>
<div align="center"> Fonte: Elaborada pelo autor, 2026. </div>


Um abrigo metereológico (Figura 1) é uma estrutura feita para proteger os sensores responsaveis por medir a temperatura e umidade. Em seu interior, as condição ambiente média é mantida. O tipo utilizado neste projeto se denomina escudo de radiação.

<div align="center"> Figura 2 </div>
</p>
<p align="center">
  <img src="../imagens/sensor_de_umidade_e_temperatura_dht22.jpg" width="300">
</p>
<div align="center"> Fonte: https://www.smartkits.com.br/sensor-de-umidade-e-temperatura-dht22-am2302?srsltid=AY6E9626iqrJhF9XpSFJXxBvOlWJDOfUcRf7JU0ePZL1AWJZu3qaJ3cV </div>

</p>

<div align="center"> Figura 3 </div>
</p>
<p align="center">
  <img src="../imagens/dht_2.png" width="300">
</p>
<div align="center"> Fonte: https://www.makerhero.com/produto/sensor-de-umidade-e-temperatura-am2302-dht22/?srsltid=AY6E961Fgu3ya-b2LZcUChJhp9OBGM6QQoIEqsSLi4UzD2SZsOZtf6ah </div>


</p>

Nas Figuras 2 e 3, está presente o sensor de umidade e temperatura DHT22. As ligações entre o sensor e o ESP32 são simples. O sensor possui 4 pinos: VCC, GND, DATA e NC (não possui utilidade). Conecte o pino 2 do DHT22 ao GPIO4 do ESP32. Entre a alimentação e o canal de dados, conecte um resistor cerâmico de 10Kohm, funcionando como um pull-up.

<div align="center"> Figura 4 </div>
</p>
<p align="center">
  <img src="../imagens/ligação_dht22_esp32.png" width="1000">
</p>
<div align="center"> Fonte: Elaborada pelo autor com auxilio de IA, 2026.</div>
