This example shows how to condition experimental data for effective LFPSO fitting.
An experimental curve was added to the project. 

![image](https://github.com/OleksiyPenkov/X-RayCalc3/assets/44129586/6a2691e3-923a-4f57-bf8d-08ff58e53f31)

Issues: 
1) Long noisy tail
2) Shadowed region at the beginning of the curve
3) Noise
4) The curve is not a normalized property, which appeared after switching to a linear scale:

![image](https://github.com/OleksiyPenkov/X-RayCalc3/assets/44129586/2caa2acf-7393-4569-bee0-81725ce507f3)

The data were conditioned as follows:
**Step 1:**  Normalization. Based on the intensity comparison at 0.4 degrees, the experimental curve should be divided by 0.099 (Main menu - Data - Normalize ...)

![image](https://github.com/OleksiyPenkov/X-RayCalc3/assets/44129586/86d5a612-d163-4ae1-b497-0008bf975788)

**Step 2:** Smoothing (Menu - Data- Smooth)
  
![image](https://github.com/OleksiyPenkov/X-RayCalc3/assets/44129586/1518a51b-b751-4b1a-bfb1-c7a5cd19b60f)

**Step 3:** Trim excess data points. 
* Set the calculation range from 0.4 to 4.5 degrees.
* Click "Calc". Pay attention to the value of the error function (4169.03)
* Select Main Menu - Data - Trim. 
* Click "Calc" again. The error function was reduced to a value below 20.
Now the curve is ready for the fitting:

![image](https://github.com/OleksiyPenkov/X-RayCalc3/assets/44129586/f09226c4-79c0-44dc-85f4-239da700bf89)

Fitting result (Polynomial fit for layer thicknesses):

![image](https://github.com/OleksiyPenkov/X-RayCalc3/assets/44129586/5549da20-9a9d-4a25-83fd-e25cf2a3ca7c)





 
