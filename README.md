public class Main {
    public static void main(String[] args) {
                String[] Gymnasium = {"GYM1", "GYM2", "GYM3"};
                String[] month = {"Month 1", "Month 2", "Month 3"};
                int[][] WeightLoss = {
                        {10, 20, 27},
                        {22, 5, 20},
                        {30, 20, 10}
                };

                System.out.println("GYM WEIGHTLOSS APPLICATION");
                System.out.println("----------------------------------------------------------------------------------------");
                System.out.printf("%-10s %-8s %-8s %-8s %-8s %-8s %-8s %-8s\n", " ", month[0], month[1], month[2] , "TOTAL", "AVE", "MIN", "MAX");
                System.out.println("----------------------------------------------------------------------------------------");

                for(int i = 0; i < WeightLoss.length; i++) {
                    int GymnasiumTotal = 0;
                    int min = WeightLoss[i][0];
                    int max = WeightLoss[i][0];
                    System.out.printf("%-13s", Gymnasium[i]);

                    for(int j = 0; j < WeightLoss[i].length; j++) {
                        System.out.printf("%-8d", WeightLoss[i][j]);
                        GymnasiumTotal += WeightLoss[i][j];
                        if ( WeightLoss[i][j] < min) min = WeightLoss[i][j] ;
                        if ( WeightLoss[i][j] > max) max = WeightLoss[i][j] ;
                    }

                    System.out.printf("%-11d", GymnasiumTotal);

                    double average = (double) GymnasiumTotal / WeightLoss[i].length;

                    // BUG FIX 1: Changed %-8d to %-8.1f to properly handle the decimal value
                    System.out.printf("%-8.1f", average);

                    // BUG FIX 2 & 3: Added a template for both min and max (%-8d %-8d) and \n to start a new line
                    System.out.printf("%-8d %-8d\n", min, max);
                }
            }
        }
