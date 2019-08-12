## Programação Lua para placa NODEMCU utilizando ESPlorer no Ubuntu 18.04

- Para programar a placa deve-se criar uma build com as funcionalidades que você deseja e baixar o firmware no site https://nodemcu-build.com/ 
- Informe o e-mail para receber o firmware;
- Selecione as funcionalidades:

![](https://lh3.googleusercontent.com/6UTgnsfAKGzql5IcYffx2A0Vom2y3H6VMlTo45y64VaeJrTG4hqOOhChuPErpZ5MpElQX1g0cY_jGPQz7xMj9N5w44w8uIHZbjTSvJlgCEK6_T4sdfNGZb34UUEzcgRG26cySMiVqoad1MsKXnMktwBE1NdMAqn1xIbC5VZ_f-rY6ix5hpW0iv0VWu15VfifitkuEw5vc0awOR03IRAvhGa0K1Jx2G11zE82LSo8J_9T4csbWtUsOUW-xOjZQ7C6eRE9m1vmNAkqkqe1axfxYmB4_CuCszioxmv6VbDnIe-JVoCIACHkcVS2rapNWLwC1ecpOfForEnWWdTiWR3YK0GvqrbOA5WrlGD_45NQXRRFN9A7M0LIQM8WkXEhsU6r5wGkVuhidkOsdVeDS7BEV6OBtlWf4A_Gufq7K4j3ScqOcpTxgh0zVhGrJQzYP5bhaqPn2tCzXkfOaCth97ryoaBz-_JABDtX7-pBH6kICdfQUN-g5RI9IgZTiMVAh3jFZBWmh0VHXO8qFtGQmX2AKPnrDt0MZXIut9ki7sXXCzXQLVpauRGmM5eqhwmBajmkj0J2ykkLPGqwONb1VtXfwU0xxFdnjY-GGLM3cY99YqPF5fj6DNHlR_omo5tu05Jwj9hT8_3zlRSciFyh9Nktoiz4qF7yIsFafzYoVCMpWnUUbM2UFnWtO3FAYa0FrDKeL4qBC-lfI-2PG24igsqRnU8p=w617-h391-no)

- Clique no botão [Start you build];

- Você receberá um e-mail com o link de download dos binários, faça download e se lembre do diretório;

![](https://lh3.googleusercontent.com/z_VwS93WxbSGBQMBKnw7YfgiOivSfZnPsFsZo6sPKy9tqM9CEhVm40lLWfQYuLg7rKaTXzkFUaiO4FKUW6UmFJeWIDMkxR82lvrM9wguHgtKF8NBFcnYOFQQmze2X7vsZYYbqJlwC9ivvCZiBtUb_774jXjH7mUFSq1WmxEiyFUirOL2bOI42A3MptzkRib1T_geFWNVciA7iPHQ7kUl_R4DJ_FIRrFm1n0QwsQ4VogiuLHV3oeUEvLsSSCUDe6umscJiuL5lYjpLMAeqD-6ZBOoK4u-U3UWuY03gDdX2UnY18CPHVS9WtDo-II0o7tYwsXufURjf9LPSEdNEUbdkumeApM1alTjm6j7tUy1kSTM0CxntFkd8NqbHbLagChEcXS-SINaILZ92rNi0GYAEWgbo9XaOWvNtYwSN8Ogc6pyVTq-ViCWC27yIKJL4Z8fOPNnrij5oX3__Q7uHz9S4Quv3o1MggijxsC22iszTYOMCCZlhmCPFNU5YAOCAw0mR6b3g8lNBHr0wtSHmil9XOHCB7LULKc1834tqB2fK3G6anxApj6dfLIxb2pgqthzb_25fOdRK6h1OadVzsUoAICyT5BseNDvKxRgpK7ofzruBN4XXFTPvTmPS9PPuyHspNYhzaTTV0zUj1eqpV1V3Kxs2sKkPfXdZOUHbpCLtxQ-LIBVgrqNELVtpxNBqoq9B6-He8nVX9Zw7i-JCZqNvuUc=w1228-h382-no)

- No meu caso baixei o [- float: https://nodemcu-build.com/builds/nodemcu-master-10-modules-2019-08-09-12-20-34-float.bin];


***
- É necessário o esptool, instruções de instalação em https://github.com/themadinventor/esptool.git;

- No terminal execute o comando: 
> esptool.py --port /dev/ttyUSB0 --baud 115200 write_flash --flash_size=detect -fm dio 0 /home/[local onde foi baixado o .bin]/nodemcu-master-10-modules-....-float.bin
- /dev/ttyUSB0 é a porta que o nodemcu está conectado, pode variara numeração, como: /dev/ttyUSB1

- Formatar a memória: esptool.py --port /dev/ttyUSB0 erase_flash


***
- Baixe o ESPlorer em https://github.com/4refr0nt/ESPlorer
- Trata-se em uma IDE para codificação e gravação do código no nodemcu. É multiplataforma (escrita em java) e é executada através do ESPlorer.jar

![](https://lh3.googleusercontent.com/uDfLgG0HkQkukeLvLWtAfaFvea7Y8dCJ44U3pQYBKcbvejBG9Ob5cBNECGVeZvLcJLg3bIRz5G1c8lRUtZnPiWfuGWWbXcCO_uWJAdNtlOa2unpU6ogLR6TQ2bwXYoV41wWJ1TDo53XIvFwakdZhjMkJeNv-0jwHmySQMqiBhwLrk9jgIkKfwrYYH1t7XdTCuoVDZcbINipHGNtVigY58mdXapwPu0HU-FI_yQOCDUN0RXvq7s9FK4isYlaEHoOEEhS9obIv3TFzjAwR4fYzDyMvTJKUksV8ubp-d-ZKkStYJVcNjPmH1VU_hBvd1BnrZ78U0iiRZjRJoo8lZNOWpNrMzYxZwTKsUEb7dKlFP6BjozLqPE3GU0v11MEg8dz4TEOBhkiwBNE3BpGSyrcBjpklCc6_j7uosECIsMgSdV9Pt1hr4AlIk9nb4YObKxsP1igxP3_yRV3QkVYWpb8bwvBVMiKHWBsL_m91E9EWb9uUsDmuL2lRGyDWkJx_4C0sPy6FWLLa4j18TNEoa2ZTSkTVlJGwz5ykZhPjYevuwcpPRkPGbglcnfRiZqv6pjM9LRGOqrowZH789OJfrv2KjdQV3Af91Tnksghay7Sj0HubbjPz1Hm25e2j69Eg1LSzo60Oqu9Jrki5C6_EoRyCtwUjuopr2PDdPW8Pg3ZdSx8VPTI3jhkXpMgRHDTHSeXU9V1xrxBgz2ckT-Gxp6uhwh-A=w508-h289-no)


***

## Blink Lua

![](https://photos.google.com/u/1/share/AF1QipNk426X3UjMaEArxxCpsGazCa--Jho9hcisXC7CzOip0fNKXWRxZ5CVSplrmv7vvQ/photo/AF1QipOoLK_85qKeht9lTRA2q5DrO8yWLvk4JKkcP5Z8?key=cmRheXBHZmt5SVZpYjNZVVR1M1Q4aklQMHprR0d3)

```lua
led1 = 4 -- ESP-12 LED
led2 = 0 -- NodeMCU LED

gpio.mode(led1, gpio.OUTPUT) -- Definindo saida
gpio.mode(led2, gpio.OUTPUT) -- Definindo saida

while true do
gpio.write(led1, gpio.HIGH) -- Acende
gpio.write(led2, gpio.LOW) -- Apaga

tmr.delay(1000 * 1000) --Delay de 1 segundo

gpio.write(led1, gpio.LOW) -- Apaga
gpio.write(led2, gpio.HIGH) -- Acende
tmr.delay(1000 * 1000)
end


