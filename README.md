# IMC_Calculator
# Use to calculate your IMC and check if you need to worry about your own weight. The program respond in portuguese

nome = str(input ("Digite seu nome: "))
altura = float(input ("Digite sua altura, em metros (use . ao invés de ,): "))
peso = float(input ('Digite seu peso, em quilogramas (use . ao invés de ,): '))
IMC = peso / (altura ** 2)

print ("Olá, ", nome)
if (IMC < 18.5):
    print(f"Seu IMC é de {IMC:.2f} - Baixo Peso.")
elif (IMC < 25):
    print (f"Seu IMC é de {IMC:.2f} - Peso adequado.")
elif (IMC < 30):
    print (f"Seu IMC é de {IMC:.2f} - Sobrepeso.")
elif (IMC < 35):
    print (f"Seu IMC é de {IMC:.2f} - Obesidade grau I")
elif (IMC < 40):
    print (f"Seu IMC é de {IMC:.2f} - Obesidade grau II")
else:
    print (f"Seu IMC é de {IMC:.2f} - Obesidade grau III")
