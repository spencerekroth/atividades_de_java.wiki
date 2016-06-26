Welcome to the atividades_de_java wiki!
'dear' Guys will post here my java activity resolutions.
I hope you enjoy!
create a new project in go in java:

Bem-vindos ao wiki atividade_de_java! 
Pessoal vou postar aqui minhas resoluções de atividade java.
espero que aproveitem!
crio um novo projeto no ide em java:
//posto de gasolina om desconto na bomba
package postogas1;
    import javax.swing.JOptionPane;
public class Postogas1 {
    public static void main(String[] args) {
        // declaração das variaveis combustivel, litro, preco, desconto e precofinal.
        char combustivel;
        double litro, total=0.000, preco=0.000, desconto, precofinal=0.000;
        String entrada;
        entrada = JOptionPane.showInputDialog("Escolha o combustível (A para Álcool e G para Gasolina): ");// vai solicitar a ou g para combustivel indicando 
        combustivel = entrada.charAt(0);
/* LAÇO PARA DIGITAÇÃO CORRETA DOS TIPOS DE COMBUSTÍVEIS A e G*/
        while (combustivel != 'A' && combustivel != 'G'/*  *TENTEI ADICIONAR O 'A' e o 'G' MINÚSCULO MAS NÃO DEU CERTO * */){ 
                JOptionPane.showMessageDialog(null, "DIGITE UMA OPÇÃO VALIDA [A]para Álcool [G]para Gasolina ");
                entrada = JOptionPane.showInputDialog("Escolha o combustível (A para Álcool e G para Gasolina): ");
                combustivel = entrada.charAt(0);
                JOptionPane.showMessageDialog(null, "Seu combustivel escolhido=" + combustivel);
    }
        entrada = JOptionPane.showInputDialog ("Preço por Litro:");
        preco = Double.parseDouble(entrada);
        entrada = JOptionPane.showInputDialog ("Litros:");
        litro = Double.parseDouble(entrada);   
       
        
        switch(combustivel) {
    case  'A' : // SE ESCOLHE MENOS DE 20 LITROS
        if (litro <= 20){
            total = preco * litro;
            desconto = (3 * total) / 100; 
            precofinal = total - desconto;
            JOptionPane.showMessageDialog(null, "Total: R$" +total+ "\n com desconto: R$" +precofinal+ "\n seu desconto foi de: R$" + desconto);
                }
                else if(litro > 20){ SE ESCOLHE MAIS DE 20 LITROS
                total = (preco * litro);
                desconto = (5 * total) / 100; 
                precofinal = (total - desconto) ;
JOptionPane.showMessageDialog(null, "Total: R$" +total+ "\n com desconto: R$" +precofinal+ "\n seu desconto foi de: R$" + desconto);                
            }          
            break;
    case 'G': //para gasolina SE ESCOLHE MENOS DE 20 LITROS
            if (litro <= 20){
            total = preco * litro;
            desconto = (4 * total) / 100; 
            precofinal = total - desconto;
        JOptionPane.showMessageDialog(null, "Total: R$" +total+ "\n com desconto: R$" +precofinal+ "\n seu desconto foi de: R$" + desconto);    
                }
                else if(litro > 20){ // SE ESCOLHE MAIS DE 20 LITROS
                total = preco * litro;
                desconto =  (6 * total) / 100 ;
                precofinal = total - desconto;
JOptionPane.showMessageDialog(null, "Total: R$" +total+ "\n com desconto: R$" +precofinal+ "\n seu desconto foi de: R$" + desconto);        
            }     
            break;
        }//switch
    }//main
}//class
//fim posto de gasolina
 
// juros em parcelamento até 10 x em 3 sem juros
package u2atv3exe1;
import java.util.Scanner;
/**  @author Spencer  */
public class U2atv3exe1 {
    public static void main(String[] args) {
        String nome;
        //int  valor, resultado, total, parcela, result;
        double valor, resultado, total, parcela, result;
        Scanner input = new Scanner(System.in);
        // cliente, valor e parcelas ate 3x sem juros , 4 x 1,99% sobre o valor da parcela no max 10 parcela 
         System.out.println("Digite o nome do cliente:"); // nome do cliente
         nome = input.nextLine();
        System.out.println("Valor da Compra para parcelamento R$: "); // valor da compra que será dividido
        valor = input.nextDouble();
        System.out.println("Escolha a opção de parcelamento (até 10x):");
        parcela = input.nextDouble();
while (parcela != 1 && parcela >= 11/*se a parcela for diferente de 1 à 10 ele não aceita */){ 
            System.out.println("DIGITE UMA OPÇÃO VALIDA ENTRE [1]para minimo e [10]para máximo");
            System.out.println("Escolha a opção de parcelamento (até 10x):");//persiste no loop ate decidir entre 1 e 10
        parcela = input.nextDouble();
            System.out.println("Seu parcelamento escolhido: " + parcela);
        }
 if(parcela > 3 /* quando a parcela for maior que 3 será acrescido 1,99% de juros na parcela */){
        result = valor / parcela;
        total = (1.99 * result ) / 100;
        resultado = total + result;
        System.out.println("Nome: "+ nome + "\n valor: " + valor + "\n parcela: " + parcela + "\n total " + result + "\n Total parcelado (c/ juros): : " + resultado );
        } 
        if(parcela <= 3 /* sendo o parcelamento inferior a 3 não será acrescido juros */)
            {
            result = valor / parcela;    
            System.out.println("Nome: "+ nome + "\n Valor da sua compra: " + valor + "\n Voce vai pagar em " + parcela + " parcela(s) (s/ juros) de: " + result );
            }
    }//main
}//class
// Fim loja parcelamentos até.. sem juros /acima com juros

// vetores número máximo
package atvextmaior;
import java.util.Scanner;
/**
 *
 * @author Spencer
 */
public class Atvextmaior {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // TODO code application logic here
      int razao =1, qtde =1, max, max2 = 0, novo;

Scanner entrada = new Scanner(System.in);
System.out.print("Número máximo\n" );
max = entrada.nextInt();

while(qtde<=max){
System.out.print("Digite o " +qtde +"numero\n");
novo = entrada.nextInt();

if (novo>max2){
max2=novo;
}
qtde+=razao;
}
System.out.printf("O número máximo é %d\n", max2);


    }
    
}

// fim número máximo
// vetores e mordem decrescente crescente impar par, etc...
package vetor5;
public class Vetor5 {
    public static void main(String[] args) {
            int [] vetor = { 9, 5, 7, 2, 1};
            int aux = 0;
            System.out.println("--------------------------------------");
            for (int i = 0; i < vetor.length; i++)
            {
                for (int j = 0; j < vetor.length; j++)
                {
                    if (vetor[i] < vetor[j]) // aqui só muda o sinal para inverter a ordem > decrescente < crescente
                    {
                        aux = vetor[i];
                        vetor[i] = vetor[j];
                        vetor[j] = aux;
                    }
                }
            }
            for (int k = 0; k < vetor.length; k++) {
                System.out.println("|********* ordem crescente " + vetor[k] + " ********|"); }
            System.out.println("|************************************|");
            System.out.println("|----------ordem decrescente---------|");
    for (int i = 0; i < vetor.length; i++)
            {
                for (int j = 0; j < vetor.length; j++)
                {
                    if (vetor[i] > vetor[j]) // aqui só muda o sinal para inverter a ordem > decrescente < crescente
                    {
                        aux = vetor[i];
                        vetor[i] = vetor[j];
                        vetor[j] = aux;
                    }
                }
            }
            for (int k = 0; k < vetor.length; k++)
            {
        System.out.println("|********* ordem decrescente " + vetor[k] + " ******|"); }
        System.out.println("--------------------------------------");
    }
}
// vetores  impar e par
package u2atvapvetores4;
public class U2atvapvetores4 {
    public static void main(String[] args) {
        int numeros[] ={2, 5, 8, 9, 5, 3, 99, 55, 77, 7};  
        for (int i = 0; i < numeros.length; i++) {   
    if (numeros[i]%2!=0) {  
      	//o INDICE é impar
        System.out.println("Elemento ímpar : "+ numeros[i] );   
}   
    if(numeros[i]%2==0){
       	//o Elemento é par
       	System.out.println("Elemento par   : "+ numeros[i]);
        }
    }   
} // main  
    public static boolean Par(int numeros) {   
    return (numeros % 2 == 0);   
    }         
}//class
package u2atvapvetores4;
public class U2atvapvetores4 {
    public static void main(String[] args) {
        int numeros[] ={2, 5, 8, 9, 5, 3, 99, 55, 77, 7};  
        for (int i = 0; i < numeros.length; i++) {   
    if (numeros[i]%2!=0) {  
      	//o INDICE é impar
        System.out.println("Elemento ímpar : "+ numeros[i] );   
}   
    if(numeros[i]%2==0){
       	//o Elemento é par
       	System.out.println("Elemento par   : "+ numeros[i]);
        }
    }   
} // main  
    public static boolean Par(int numeros) {   
    return (numeros % 2 == 0);   
    }         
}//class

// fim vetores


 CASO QUEIRAM MELHORAR FIQUEM A VONTADE, PORÉM ESSES SÃO ALGUNS DOS EXERCÍCIOS PARA O SEGUNDO TERMO U2 N2 DA UNP.
spencer.mc.ekroth@gmail.com -->> ..para seus comentários e colaborações, abraços!