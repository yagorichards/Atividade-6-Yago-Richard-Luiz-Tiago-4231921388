# Atividade-6-Yago-Richard-Luiz-Tiago-4231921388
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

interface Notificacao {
    void enviar(String mensagem);
}

class NotificacaoEmail implements Notificacao {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Enviando e-mail: " + mensagem);
    }
}

class NotificacaoSms implements Notificacao {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Enviando SMS: " + mensagem);
    }
}

class NotificacaoWhatsApp implements Notificacao {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Enviando WhatsApp: " + mensagem);
    }
}

class ServicoNotificacao {
    public void notificarCliente(Notificacao notificacao, String mensagem) {
        notificacao.enviar(mensagem);
    }
}


public class Main {
    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        List<Notificacao> notificacoes = new ArrayList<>();
        notificacoes.add(new NotificacaoEmail());
        notificacoes.add(new NotificacaoSms());
        notificacoes.add(new NotificacaoWhatsApp());

        System.out.println("=== Sistema de Notificações ===");
        System.out.println("1 - E-mail ");
        System.out.println("2 - SMS ");
        System.out.println("3 - WhatsApp ");
        System.out.print("Escolha uma opção: ");

        int opcao = scanner.nextInt();
        scanner.nextLine(); // limpa buffer

        System.out.print("Digite a mensagem: ");
        String mensagem = scanner.nextLine();

        ServicoNotificacao servico = new ServicoNotificacao();

        switch (opcao) {
            case 1:
                servico.notificarCliente(notificacoes.get(0), mensagem);
                break;
            case 2:
                servico.notificarCliente(notificacoes.get(1), mensagem);
                break;
            case 3:
                servico.notificarCliente(notificacoes.get(2), mensagem);
                break;
            default:
                System.out.println("Opção inválida!");
        }
    }
}
