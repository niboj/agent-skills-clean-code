# No Duplication

173
No Duplication

No Duplication

Duplication is the primary enemy of a well-designed system. It represents additional
work, additional risk, and additional unnecessary complexity. Duplication manifests
itself in many forms. Lines of code that look exactly alike are, of course, duplication.
Lines of code that are similar can often be massaged to look even more alike so that
they can be more easily refactored. And duplication can exist in other forms such as
duplication of implementation. For example, we might have two methods in a collection
class:

int size() {}
boolean isEmpty() {}

We could have separate implementations for each method. The isEmpty method could track
a boolean, while size could track a counter. Or, we can eliminate this duplication by tying
isEmpty to the deﬁnition of size:

boolean isEmpty() {
   return 0 == size();
}

Creating a clean system requires the will to eliminate duplication, even in just a few
lines of code. For example, consider the following code:

public void scaleToOneDimension(
         float desiredDimension, float imageDimension) {
      if (Math.abs(desiredDimension - imageDimension) < errorThreshold)
         return;
      float scalingFactor = desiredDimension / imageDimension;
      scalingFactor = (float)(Math.floor(scalingFactor * 100) * 0.01f);

RenderedOp newImage = ImageUtilities.getScaledImage(
         image, scalingFactor, scalingFactor);
      image.dispose();
      System.gc();
      image = newImage;
   }
   public synchronized void rotate(int degrees) {
      RenderedOp newImage = ImageUtilities.getRotatedImage(
         image, degrees);
      image.dispose();
      System.gc();
      image = newImage;
   }
To keep this system clean, we should eliminate the small amount of duplication between
the scaleToOneDimension and rotate methods:

public void scaleToOneDimension(
         float desiredDimension, float imageDimension) {
      if (Math.abs(desiredDimension - imageDimension) < errorThreshold)
         return;
      float scalingFactor = desiredDimension / imageDimension;
      scalingFactor = (float)(Math.floor(scalingFactor * 100) * 0.01f);

174
Chapter 12: Emergence

replaceImage(ImageUtilities.getScaledImage(
         image, scalingFactor, scalingFactor));
   }

public synchronized void rotate(int degrees) {
      replaceImage(ImageUtilities.getRotatedImage(image, degrees));
   }

private void replaceImage(RenderedOp newImage) {
      image.dispose();
      System.gc();
      image = newImage;
   }
As we extract commonality at this very tiny level, we start to recognize violations of SRP.
So we might move a newly extracted method to another class. That elevates its visibility.
Someone else on the team may recognize the opportunity to further abstract the new
method and reuse it in a different context. This “reuse in the small” can cause system com-
plexity to shrink dramatically. Understanding how to achieve reuse in the small is essential
to achieving reuse in the large.
The TEMPLATE METHOD2 pattern is a common technique for removing higher-level
duplication. For example:

public class VacationPolicy {
   public void accrueUSDivisionVacation() {
      // code to calculate vacation based on hours worked to date
      // ...
      // code to ensure vacation meets US minimums
      // ...
      // code to apply vaction to payroll record
      // ...
   }

public void accrueEUDivisionVacation() {
      // code to calculate vacation based on hours worked to date
      // ...
      // code to ensure vacation meets EU minimums
      // ...
      // code to apply vaction to payroll record
      // ...
   }
}

The code across accrueUSDivisionVacation and accrueEuropeanDivisionVacation is largely
the same, with the exception of calculating legal minimums. That bit of the algorithm
changes based on the employee type.
We can eliminate the obvious duplication by applying the TEMPLATE METHOD pattern.

abstract public class VacationPolicy {
   public void accrueVacation() {
      calculateBaseVacationHours();

2.
[GOF].
