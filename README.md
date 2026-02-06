[main.py](https://github.com/user-attachments/files/25140373/main.py)
import csv

class Orcamento:
    def __init__(self, tipo, quartos, garagem, criancas, vagas_extra):
        self.tipo = tipo
        self.quartos = quartos
        self.garagem = garagem
        self.criancas = criancas
        self.vagas_extra = vagas_extra

    def calcular_valor(self):
        valor = 0

        # Valores base
        if self.tipo == "apartamento":
            valor = 700
            if self.quartos == 2:
                valor += 200
        elif self.tipo == "casa":
            valor = 900
            if self.quartos == 2:
                valor += 250
        elif self.tipo == "estudio":
            valor = 1200

        # Garagem / estacionamento
        if self.tipo in ["apartamento", "casa"] and self.garagem == "s":
            valor += 300

        if self.tipo == "estudio":
            if self.garagem == "s":
                valor += 250
                valor += self.vagas_extra * 60

        # Desconto
        if self.tipo == "apartamento" and self.criancas == "n":
            valor *= 0.95

        return valor

    def gerar_csv(self, valor_mensal):
        with open("orcamento.csv", mode="w", newline="") as arquivo:
            writer = csv.writer(arquivo)
            writer.writerow(["Parcela", "Valor (R$)"])

            for i in range(1, 13):
                writer.writerow([i, f"{valor_mensal:.2f}"])


print("=== ORÇAMENTO DE ALUGUEL ===")

tipo = input("Tipo de imóvel (apartamento / casa / estudio): ").lower()
quartos = int(input("Quantidade de quartos (1 ou 2): "))
garagem = input("Deseja garagem/estacionamento? (s/n): ").lower()
criancas = input("Possui crianças? (s/n): ").lower()

vagas_extra = 0
if tipo == "estudio" and garagem == "s":
    vagas_extra = int(input("Quantidade de vagas extras: "))

orcamento = Orcamento(tipo, quartos, garagem, criancas, vagas_extra)
valor_final = orcamento.calcular_valor()

print(f"\nValor do aluguel mensal: R$ {valor_final:.2f}")
print("Valor do contrato: R$ 2.000,00 (em até 5x)")

orcamento.gerar_csv(valor_final)
print("Arquivo orcamento.csv gerado com sucesso!")
