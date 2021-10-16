Processamento:  O processamento de informações que temos na situação descrita seria:

Receber as variáveis nomeDoPaciente ,pesoDoPaciente, tipoDeLesão e        comorbidades         
Variável pesoDoPaciente é inferior a 136?
Se falso, interromper procedimento
Se verdadeiro prosseguir para etapa seguinte
Variavel pesodoPaciente   é inferior a 68 quilos?
 Se falso, prosseguir somente se o paciente for utilizar o modo estático
Se verdadeiro, prosseguir pra próxima etapa  
A variável   tipoDelesãoMedular é leve ou moderada?
Se falso interromper procedimento
Se verdadeiro, prosseguir pra próxima etapa
A variável comorbidadesAssociados não desabilitam o procedimento?
Se falso interromper o procedimento
Se verdadeiro prosseguir para etapa seguinte
Se a variável pacienteAfivelado for verdadeira o programa prosseguira para a próxima etapa
Se a variável pacienteAfivelado for falsa, o aparelho Zero g não será ligado
Caso a variável pacienteAfivelado seja aceita o zero g será ligado
Se zeroGLigado for verdadeira suspender paciente e inciar medidas para acoplação de Lokomat
Se a variável MedidasdeAcomplamento   for verdadeira acoplar o Lokomat ao paciente 
Se a variável pacienteAcoplado for verdadeira, descer paciente ao solo
Se variável pacienteAoSolo for verdadeira ligar equipamento Lokomat, para inicio de prodedimento.
Receber uma variável de tempoDeFornecido
Enquanto distanciaDeDeslocamento for inferior a variável  distanciaFornecido, o equipamento Locomat estará em funcionamento
