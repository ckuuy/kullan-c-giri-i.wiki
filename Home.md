import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        String kullaniciAdi , sifre , yanit , yeniSifre;

        Scanner i = new Scanner(System.in);

        System.out.print("Kullanıcı adınızı giriniz : ");

        kullaniciAdi = i.nextLine();

        System.out.print("Şifrenizi giriniz : ");

        sifre = i.nextLine();

        if((kullaniciAdi.equals("patika")) && (sifre.equals("java1234")) ) {

            System.out.println("Giriş Doğrulandı :)");

        }
        else{
            System.out.print("Yanlış Kullanıcı Adı veya Şifre! \n Şifrenizi yenilemek ister misiniz ? (evet/hayır) : ");

            yanit = i.nextLine();

            if (yanit.equals("evet")){

                System.out.print("Yeni şifrenizi giriniz: ");

                yeniSifre = i.nextLine();

                i.close();

                if (!yeniSifre.equals("java1234")){

                    System.out.println("Şifreniz değiştirildi ");

                } else{
                    System.out.println("Yeni şifreniz eskisiyle aynı olamaz!");
                }




            }

        }

    }

}



