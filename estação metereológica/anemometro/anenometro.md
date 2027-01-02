# Anemômetro

O anemômetro é um dispositivo que mede a velocidade do vento com base na rotação de um eixo (Figura 1).

<div align="center"> Figura 1 </div>
</p>
<p align="center">
  <img src="../imagens/anemometro.png" width="500">
</p>
<div align="center"> Fonte: Elaborada pelo autor, 2027. </div>
</p>

Neste projeto, será utilizado o sensor KY-025 para detectar as rotações do anemômetro em torno do seu próprio eixo e, a partir da frequência dos pulsos gerados, determinar sua velocidade angular.
Utilizando as equação abaixo, é possível deduzir a velocidade do vento através da frequência de rotação do eixo.

$$
v = 2\pi \cdot f \cdot r
$$

O raio do eixo rorativo do anenômetro mede 13mm. Adotando $$\pi$$ como 3,14159:

$$v = 2\pi \cdot f \cdot 0,013 \approx 0,0817f$$

Será posicionado 1 imã no eixo do anemômetro. O sensor KY-025 (Figura 2) possui um bulbo com duas lâminas metálicas. Quando o campo magnético se aproxima, as lâminas se fecham, e o módulo envia um nível baixo na saída digital. Desse modo, definindo um determinado período de tempo para registrar cada sinal, é possivel deduzir a frequência de rotação do eixo. O padrão adotado será o RPM (rotações por minuto).

<div align="center"> Figura 2 </div>
</p>
<p align="center">
  <img src="../imagens/ky025.jpg" width="500">
</p>
<div align="center"> Fonte: https://stemvolt.in/product/ky-025-magnetic-reed-switch-sensor-module/ </div>
</p>
