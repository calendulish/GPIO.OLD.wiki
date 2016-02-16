Os tons/notas são criados ao pulsar ao alto-falante usando PWM
para criar frequências. Cada nota tem uma frequência criada pela
variação do período de vibração (period of vibration), medido em µs.
Temos que calcular a largura do pulso (pulse-width) para ser metade
do período. Basicamente temos que pulsar o alto-falante em HIGH até
a largura do pulso (pulse-width) e então LOW, da mesma forma. Esses
pulsos vão criar uma vibração equivalente a frequência desejada.

Então temos, na ordem:

1) Frequência
freq = A3 = Lá na 3ª oitava
freq = 440hz

2) período
period = 1s/freq (em hz)
period = 1/440
period = 0.002272728s
Nota: Temos o period em S, mas precisamos em µs
period = period*1000000 (de s para µs)
period = 0.002272728*1000000
period = 2272.728

3) Ciclo de trabalho
dutyCycle = period(µs) / 2p
dutyCycle = 2272.728 / 2
dutyCycle = 1136.364

4) Divisor do clock
divisor = clock base / frequencia de afinação
Tendo que o clock base do pwm é 19.2mhz:
divisor = (19.2x1000)/440
divisor = 43.6363636364