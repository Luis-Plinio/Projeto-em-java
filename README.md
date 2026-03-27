Projeto: Sistema de Veículos em Java
Descrição do Projeto

Este projeto foi desenvolvido para praticar os conceitos fundamentais da Programação Orientada a Objetos (POO) em Java.
O sistema modela diferentes tipos de veículos (Carro, Moto e Caminhão) e suas funcionalidades, demonstrando a aplicação dos pilares da POO: Abstração, Encapsulamento, Herança e Polimorfismo.

Estrutura de Classes
1. Classe Base: Veiculo
Tipo: abstrata
Atributos:
private String marca
private String modelo
private int ano
Métodos:
public abstract void acelerar() → método abstrato que será implementado pelas subclasses.
public abstract void frear()
getters e setters para acessar os atributos de forma encapsulada.

Pilares aplicados:

Abstração: define os métodos acelerar() e frear() sem se preocupar com a implementação específica.
Encapsulamento: atributos são private e acessados via get e set.
2. Subclasses: Carro, Moto, Caminhao
Herança: todas estendem Veiculo.
Polimorfismo: sobrescrevem os métodos acelerar() e frear() com comportamento específico.

Exemplo:

public class Carro extends Veiculo {
    @Override
    public void acelerar() {
        System.out.println("O carro está acelerando!");
    }

    @Override
    public void frear() {
        System.out.println("O carro está freando!");
    }
}
3. Interfaces (opcional)
Poderia ter uma interface Eletrico para veículos elétricos, com métodos como carregarBateria().
Demonstraria polimorfismo adicional, já que uma classe poderia implementar várias interfaces.
Como Executar
Compile todas as classes com o Java:
javac *.java
Execute o Main.java:
java Main
Exemplo de Uso
public class Main {
    public static void main(String[] args) {
        Veiculo carro = new Carro();
        carro.setMarca("Toyota");
        carro.setModelo("Corolla");
        carro.setAno(2022);

        carro.acelerar(); // O carro está acelerando!
        carro.frear();    // O carro está freando!
    }
}

Saída esperada:

O carro está acelerando!
O carro está freando!
Pilares da POO aplicados
Abstração: classe Veiculo define métodos abstratos que representam ações de qualquer veículo.
Encapsulamento: atributos privados e acessados via getters e setters.
Herança: Carro, Moto e Caminhao herdam de Veiculo, reaproveitando atributos e métodos.
Polimorfismo: objetos de tipos diferentes podem ser tratados como Veiculo e ainda executar seu comportamento específico.
Evoluções Possíveis
Criar classes adicionais como VeiculoEletrico ou VeiculoAutonomo.
Implementar interfaces adicionais para funcionalidades específicas (ex: Transportavel ou Recarregavel).
Adicionar métodos adicionais para simular consumo de combustível ou carga útil do veículo.
