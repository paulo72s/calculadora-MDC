import java.util.Scanner;

public class MDC {
    public static int calcularMDC(int a, int b) {
        while (b != 0) {
            int resto = a % b;
            a = b;
            b = resto;
        }
        return a;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite o valor de a: ");
        int a = scanner.nextInt();
        System.out.print("Digite o valor de b: ");
        int b = scanner.nextInt();
        scanner.close();

        if (a > b && a > 0 && b > 0) {
            System.out.println("O MDC(" + a + ", " + b + ") = " + calcularMDC(a, b));
        } else {
            System.out.println("Certifique-se de que a > b e ambos são inteiros positivos.");
        }
    }
}
