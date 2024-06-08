# Required software

- [MATLAB](https://www.mathworks.com/products/matlab.html) version 2019b or later, no additional MathWorks toolboxes are required
- [RAVEN Toolbox](https://github.com/SysBioChalmers/RAVEN) 2.9.2 or later, see [installation instructions](https://github.com/SysBioChalmers/RAVEN/wiki/Installation)
- Optional: [Gurobi Optimizer](https://www.gurobi.com/solutions/gurobi-optimizer/) solver to be used by RAVEN, see [installation instructions](https://github.com/SysBioChalmers/RAVEN/wiki/Installation#gurobi). [SCIP](https://github.com/SysBioChalmers/RAVEN/wiki/Installation#solvers) is an open-source alternative. The RAVEN default glpk solver is not recommended
- [Docker](https://www.docker.com/) for running DLKcat, see [installation instructions](https://docs.docker.com/get-docker)

***

# Installation
Choose one of the three alternatives: [easy](#easy) / [medium](#medium) / [advanced](#advanced), followed by [activation in MATLAB](#activation-in-matlab).

### Easy
* Open [Add-Ons Explorer](https://se.mathworks.com/help/matlab/matlab_env/get-add-ons.html) in MATLAB: in the Home tab and the Environment section, click the Add-Ons icon
* Search for `GECKO Toolbox` and click `Add` -> `Add to MATLAB`
* Run [activation in MATLAB](#activation-in-matlab)

> ### Upgrade GECKO after Easy installation
> * Run `GECKOInstaller.uninstall` to remove all mentions of the GECKO folder and subfolders from the MATLAB path. This prevents potential warning messages regarding non-existing paths when opening MATLAB anew
> * In the Home tab, click on Help > Check for Updates
> * Click on the Update button for GECKO Toolbox
> * If GECKO Toolbox is not mentioned among the Updates, it might help to restart MATLAB
> * Run [activation in MATLAB](#activation-in-matlab)

### Medium
* Download the latest [release](https://github.com/SysBioChalmers/GECKO/releases) of the GECKO Toolbox
* Extract the ZIP file to your favourite directory
* Run [activation in MATLAB](#activation-in-matlab)

> ### Upgrade GECKO after Medium installation
> * Run `GECKOInstaller.uninstall` to remove all mentions of the GECKO folder and subfolders from the MATLAB path. This prevents potential warning messages regarding non-existing paths when opening MATLAB anew
> * Close MATLAB
> * First delete the complete `GECKO` folder from your computer
> * Download the latest [release](https://github.com/SysBioChalmers/GECKO/releases) of the GECKO Toolbox
> * Extract the ZIP file to your favourite directory
> * Run [activation in MATLAB](#activation-in-matlab)

### Advanced
* This approach is recommended, but requires `git` to be installed
* In Terminal/Command Prompt, navigate to the desired installation directory and run the following Git command:
```bash
git clone --depth=1 https://github.com/SysBioChalmers/GECKO .git
```
* Run [activation in MATLAB](#activation-in-matlab)

> ### Upgrade GECKO after Advanced installation
> * Run `GECKOInstaller.uninstall` to remove all mentions of the GECKO folder and subfolders from the MATLAB path. This prevents potential warning messages regarding non-existing paths when opening MATLAB anew
> * Close MATLAB
> * Through your usual git routines, pull and checkout the latest commit on the `main` branch
> * Run [activation in MATLAB](#activation-in-matlab)

***

## Activation in MATLAB
* Skip step 1 if GECKO was installed as MATLAB Add-On ([easy](#easy)):
1. In MATLAB, navigate to the directory where GECKO was installed: `cd('C:\path\to\GECKO') % Modify to match GECKO folder and operating system`
2. In the MATLAB Command Window, run `GECKOInstaller.install`

All set! 🚀