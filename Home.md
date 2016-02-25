Welcome to the Lab14b wiki!

import java.util.ArrayList;
import java.awt.*;
import java.applet.*;

public class Train extends Applet
{
   public void addCar(String n, int x, int y)
   {
   
   ArrayList<RailCar> railCars = new ArrayList<RailCar>();
   
   String name;
   int xx;
   int yy;
   
   name = n;
   xx = x;
   yy = y;
   
   
   }
 
   public void showCars(Graphics g)
   {
   for (RailCar railCar : railCars)
         railCar.drawCar(g);
   
   }






}