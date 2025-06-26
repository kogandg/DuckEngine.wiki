Currently only one integrator is added, the raytracing integrator. Next a pathtracing integrator will be added

# Integrator
The goal of this rendering is to solve the rendering equation:

![image](https://github.com/user-attachments/assets/21f8e796-ee50-4cbd-ac8c-4276297c0325)

![image](https://github.com/user-attachments/assets/6963caeb-31e3-4250-895b-2699fe1952ba)

An integrator is what solves this equation, or rather the integral component in the above equation.

# Raytracing Integrator

This integrator supports recursive raytracing with point and directional lights. 

Lighting and shadows are calculated at each point by the equation:

$$ I = A + E + \sum_{i} V_i \frac{L_i}{c_0 + c_1 r + c_2 r^2} \left(D \max(N \cdot L, 0) + S \max(N \cdot H,0)^{s}\right) $$

where $I$ is the final intensity, $A$ is the ambient term, $E$ is the self-emission, and the diffuse $D$ and specular $S$ are summed over all lights $i$ with intensity $L_i$. $N$ is the surface normal, $L$ is the direction to the light, $H$ is the half-angle, and $s$ is the shininess. For ray tracers, there is an additional term $V_i$ which is the binary visibility to the light, corresponding to shadows. 

The raytracing is recursive, so a ray is shot from the reflected direction of the hit ray and is added to the final intensity weighted by the specularity $S$. This reflected ray may spawn additional reflections, so the maximum depth is controlled by a maximum depth parameter.

This integrator can create such images:
 
![scene-diffuse](https://github.com/user-attachments/assets/44c6b650-c21d-48ed-90eb-06b752658e74)
![scene-specular](https://github.com/user-attachments/assets/d199bbfe-9df3-4e64-840d-70891015179e)
![scene-spheres](https://github.com/user-attachments/assets/e7400634-4781-4202-aa73-7681bcbec70a)
![scene-box](https://github.com/user-attachments/assets/ebef0cdf-0f35-43bd-8b90-ad7d215fcb8c)
![scene-dragon](https://github.com/user-attachments/assets/a1788917-e645-4932-8f87-8731e1c7ba89)
