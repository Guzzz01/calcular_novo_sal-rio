# calcular_novo_salario
Objetivo é criar uma lógica em Python para calcular aumento de salário, tendo dois critérios condicionais.

# Exercício Python 034: Escreva um programa que pergunte o salário de um funcionário e calcule o valor do seu aumento.
# Para salários superiores a R$1250,00, calcule um aumento de 10%. Para os inferiores ou iguais, o aumento é de 15%.

salário = float(input( ' Qual seu salário? R$  '))

if salário > 1250:
    novo= salário + (salário * 0.10)
else:
    novo = salário + (salário * 0.15)

print( ' Seu salário passa de R${} para R${}'.format(salário,novo))
