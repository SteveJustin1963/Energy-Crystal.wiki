Here's a single file that will work in Octave:

```octave
% X-ray Crystallography Analysis Program
% Based on SILLIAC implementation described by H.C. Freeman

 

% Define unit cell parameters (a, b, c, alpha, beta, gamma)
unit_cell = [5.0, 5.0, 5.0, 90, 90, 90];  % Simple cubic cell

% Define atomic positions (fractional coordinates)
atoms = [0.0, 0.0, 0.0;    % Origin
         0.5, 0.5, 0.5];   % Body center

% Define atom types (e.g., atomic numbers)
atom_types = [26, 26];     % Iron atoms

% Generate test hkl indices
[h, k, l] = meshgrid(-2:2, -2:2, -2:2);
hkl = [h(:), k(:), l(:)];

% Constants and parameters
lambda = 1.54; % X-ray wavelength (Angstroms, Cu K-alpha)
B = 2.0;      % Temperature factor parameter

% Initialize output arrays
n_reflections = size(hkl, 1);
structure_factors = zeros(n_reflections, 1);

% Main structure factor calculation loop
for i = 1:n_reflections
    h_val = hkl(i, 1);
    k_val = hkl(i, 2);
    l_val = hkl(i, 3);
    
    % Calculate Bragg angle
    d_star_sq = (h_val^2/unit_cell(1)^2 + k_val^2/unit_cell(2)^2 + l_val^2/unit_cell(3)^2);
    sin_theta_over_lambda = sqrt(d_star_sq)/2;
    theta = asin(sin_theta_over_lambda * lambda);
    
    % Initialize structure factor for this reflection
    F_real = 0;
    F_imag = 0;
    
    % Sum over all atoms
    for j = 1:size(atoms, 1)
        % Get atomic coordinates
        x = atoms(j, 1);
        y = atoms(j, 2);
        z = atoms(j, 3);
        
        % Calculate atomic scattering factor (simplified for Fe)
        if atom_types(j) == 26  % Iron
            f = 10 - 2*sin_theta_over_lambda + 0.2*sin_theta_over_lambda^2;
        else
            f = 8 - 1.5*sin_theta_over_lambda + 0.15*sin_theta_over_lambda^2;
        end
        
        % Calculate temperature factor
        T = exp(-B * sin_theta_over_lambda^2);
        
        % Calculate phase factor
        phi = 2*pi*(h_val*x + k_val*y + l_val*z);
        
        % Add contribution to structure factor
        F_real = F_real + f * T * cos(phi);
        F_imag = F_imag + f * T * sin(phi);
    end
    
    % Store calculated structure factor
    structure_factors(i) = complex(F_real, F_imag);
end

% Calculate electron density map
nx = 32; ny = 32; nz = 32;
rho = zeros(nx, ny, nz);

% Grid points in fractional coordinates
x = linspace(0, 1, nx);
y = linspace(0, 1, ny);
z = linspace(0, 1, nz);

% Calculate electron density at each grid point
for ix = 1:nx
    for iy = 1:ny
        for iz = 1:nz
            sum_F = 0;
            
            % Sum over all reflections
            for i = 1:length(structure_factors)
                h_val = hkl(i, 1);
                k_val = hkl(i, 2);
                l_val = hkl(i, 3);
                
                % Calculate phase factor
                phi = 2*pi*(h_val*x(ix) + k_val*y(iy) + l_val*z(iz));
                
                % Add contribution to electron density
                sum_F = sum_F + abs(structure_factors(i)) * ...
                       exp(-1i * angle(structure_factors(i)) + 1i * phi);
            end
            
            rho(ix, iy, iz) = real(sum_F)/length(structure_factors);
        end
    end
end

% Visualize results
figure(1);
imagesc(squeeze(rho(:,:,ceil(end/2))));
colorbar;
title('Electron Density Map (z=1/2)');
xlabel('x'); ylabel('y');

figure(2);
plot3(hkl(:,1), hkl(:,2), abs(structure_factors), 'o');
title('Structure Factor Magnitudes');
xlabel('h'); ylabel('k'); zlabel('|F|');

% Print some statistics
fprintf('Unit cell: a=%.2f, b=%.2f, c=%.2f\n', unit_cell(1), unit_cell(2), unit_cell(3));
fprintf('Number of reflections calculated: %d\n', n_reflections);
fprintf('Maximum structure factor magnitude: %.2f\n', max(abs(structure_factors)));
fprintf('Maximum electron density: %.2f\n', max(rho(:)));

```

This script:
1. Defines a BCC iron crystal structure
2. Calculates structure factors using simplified atomic scattering factors
3. Computes an electron density map using Fourier synthesis
4. Displays:
   - A slice of the electron density map
   - A 3D plot of structure factor magnitudes
   - Basic statistics about the calculation

I've simplified it by:
1. Removing separate functions
2. Inlining all calculations
3. Using simplified atomic scattering factors
4. Adding more informative output

The electron density map should show peaks at the atom positions (0,0,0) and (1/2,1/2,1/2), and the structure factors should show the characteristic pattern for a BCC lattice.

![image](https://github.com/user-attachments/assets/f971760f-b920-4f49-a756-06178d3c8bc3)

![image](https://github.com/user-attachments/assets/6b9d7255-44e1-42ca-8efe-05548fcd642d)



