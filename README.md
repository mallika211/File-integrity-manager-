import java.nio.file.*;
import java.util.Scanner;

public class FileIntegrityMonitor {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        try {
            System.out.print("Enter directory to monitor: ");
            String input = scanner.nextLine().trim();
            
            Path path = Paths.get(input);

            if (!Files.exists(path) || !Files.isDirectory(path)) {
                System.out.println("Invalid directory.");
                return;
            }

            System.out.println("Monitoring started on: " + path.toAbsolutePath());

        } catch (InvalidPathException e) {
            System.out.println("Invalid path format.");
        } finally {
            scanner.close();
        }
    }
}


