# Length-string
package String;

public class ReverseString {
    public static void main(String[] args) {


        String s = "hello";
        String rev="";
        for (int i = 4; i>=0 ; i--) {
            rev=rev+s.charAt(i);
        }
        System.out.println(rev);
    }
}
