Como utilizar a placa NT500 controlador para motor dc com escovas ate 50A?

A placa precisa ser alimentada no plug VCC-MOTOR com a voltagem do motor (de 4 a 48volts);

![image](https://github.com/NelsonBordin/controladoramosfet50A/assets/147778397/3baa2b8c-bee6-4eec-a950-59a8fcb938a3)

Na imagem destaca-se o conetor de energia para alimentar o motor.

Apos isso, os fios do motor devem ser ligados ao conector MOTOR destacado na figura abaixo:
![image](https://github.com/NelsonBordin/controladoramosfet50A/assets/147778397/ac72d7a6-2254-4101-a3af-751f78ecbcf0)

Na iamgem em vermelho destaca-se o conector para os fios do motor.

O controle do motor é feito no conector CONTROLE onde a tabela da verdade indica a lógica do funcionamento:

![Tabela](https://github.com/NelsonBordin/controladoramosfet50A/assets/147778397/4d549431-97c5-4c3b-b4e9-bd9e6a706e9f)


O controle de velocidade deve ser aplicado em uma das entradas ou em ambas, um PWM irá comutar o gate dos mosfets gerando
a tensao de controle necessária para a variação de velocidade do motor.

Abaixo uma imagem com o esquema completo montado em um motor DC:
![ESQUEMA DE MONTAGEM](https://github.com/NelsonBordin/controladoramosfet50A/assets/147778397/da72c6d9-2476-4a76-b930-59eaa05c0eb1)



