_BlipReco_ refers to a class of algorithms (_BlipRecoAlg_) that identify MeV-scale charge depositions in the LArTPC and reconstruct them in 3D by matching contiguous clusters of hits between the three wire planes. These tools were originally developed in MicroBooNE (see [PRD 109 052007](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.109.052007) and [PRD 111 032005](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.111.032005)), and are designed to be easily integrated into a broad range of analyses and reconstruction frameworks in LArSoft.

The first part is a crash course in setting up `dunereco`. If you already have a local working area that you want to integrate BlipReco into, skip ahead to the steps on getting and using the code.




# Setting up the code

## Setting up from scratch

In the DUNE GPVM, first set up an SL7 container by running this command:

`sh /nashome/w/wforeman/setup/sl7-dune.sh`

Then, copy this setup script below to your own area and edit the top variables to point to your own user area and choose the name of a custom subdirectory:
`/exp/dune/data/users/wforeman/tutorials/blipreco/dune_blipreco_tutorial.sh`

```bash
# User area in 'app'
USERDIR="/exp/dune/app/users/USERNAME"

# Name of project area to be created
PROJ="myarea"

# 'dunereco' version
VERSION="v09_91_01d00"
QUALS="e26:prof"

# Define development area. I like to keep this as a seperate
# subdirectory ("/dev") under the main project directory that
# was defined above, but feel free to customize.
PROJDIR=$USERDIR/$PROJ
SOFTDIR=$PROJDIR/dev

# Source DUNE software
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
export MRB_PROJECT="dunesw"
export UPS_OVERRIDE='-H Linux64bit+3.10-2.17'

# If an area already exists, source the local products
if [ -d "$SOFTDIR" ]; then
  cd $SOFTDIR
  source localProducts*/setup
  mrbsetenv
  setup $MRB_PROJECT $MRB_PROJECT_VERSION -q $MRB_QUALS
  mrbslp

# otherwise, create a new area
else
  mkdir -p $SOFTDIR
  cd $SOFTDIR
  mrb newDev -v $VERSION -q $QUALS
  source localProducts*/setup
  mrb g -t v09_91_01d00 dunesw
  mrb g -t v09_91_01d00 dunereco
    cd $MRB_SOURCE/dunereco
    git remote add wmf git@github.com:wforeman/dunereco.git
    git fetch wmf; git checkout wmf/feature/wforeman_bliprecoDUNE
  mrbsetenv
  mrb i
  mrbslp
fi
```

## Updating an existing dunereco development area

If you already have a localProducts area with the `dunereco` repository at `v09_91_01d00`, you can either check out the bliprecoDUNE feature branch or merge it into your existing area.

First add the remote repository:
```bash
cd $MRB_SOURCE/dunereco
git remote add wforeman git@github.com:wforeman/dunereco.git
git fetch wmf
```

To check out the branch:
```bash
git checkout wmf/feature/wforeman_bliprecoDUNE
```

To merge into your existing area:
```bash
git merge wmf/feature/wforeman_bliprecoDUNE
```
(you may have to resolve some merge conflicts)







# Generating some MC electrons

To generate low-energy (0-5 MeV) isotropic electrons randomly in the TPC, copy these two files to your local working area:
```
/exp/dune/data/users/wforeman/tutorials/blipreco/prod_eminus_0to5MeV_isotropic_dune10kt_1x2x6.fcl
/exp/dune/data/users/wforeman/tutorials/blipreco/gen_eminus.sh
```

To generate 5 events, run the command below. Each event will contain 100 electrons randomly distributed in the ‘1x2x6’ subvolume of the DUNE 10kt geometry, and run them through the detsim and reconstruction:
```
source gen_eminus.sh 5
```







# Running BlipReco

The blip reconstruction algorithm lives in the `dunereco` repository set up in the steps above, under the subdirectory _BlipRecoDUNE_. This algorithm works by first clustering adjacent hits together on each plane that aren't associated with any 3D reconstructed tracks, and then  matching them between wireplanes to reconstruct MeV-scale “blips” of deposited energy. BlipReco only requires that the input event contain collections of `recob::Hits`. The inclusion of `recob::Tracks` (and associations between those tracks and the input hits) as well will improve the performance of the algorithm.

The analyzer module `BlipAna_module.cc` can be used to process reconstructed data/MC files and create TTree objects encoding information about all the blips found in the event. To run the module, do

```
lar -c run_blipana_dune10kt_1x2x6.fcl RECOFILE.root
```

The resulting TTree includes branches with information about 
* **hit clusters** (`hitclust_variable`) — clusters of hits on specific wire planes
* ***blips*** (`blip_variable`) — 3D reconstructed blips that were formed by matching hit clusters
* ***true energy deposits*** (`edep_variable`) — contiguous energy deposits from the G4 simulation
* ***MC particles*** (`part_variable`) — MC particles in the event

For more information about the various branches and their meaning, you can check out the code comments within the module file itself (`dunereco/BlipRecoDUNE/BlipAna_module.cc`). For example, shown below are the variables relevant to 3D blips.

<img src="https://github.com/user-attachments/assets/c0bf413e-62ec-4ee2-8656-83a2893cf736" width="800">

To run the BlipAna module on data files from other experiments, use these specialized fhicls found in the `BlipRecoDUNE/job/ana` subdirectory:
* **ProtoDUNE-SP**: run_blipana_pdunesp.fcl
* **ProtoDUNE-HD**: run_blipana_pdunehd.fcl





# Analysis using ROOT macros

The output ROOT TTree can be processed in a number of ways; here we’ll cover the basics of how to read it with a bare-bones ROOT/C++ macro (more information on macros can be found on the [ROOT website](https://root.cern/manual/root_macros_and_shared_libraries/).

An example macro can be found in

`/exp/dune/data/users/wforeman/tutorials/blipreco/macro`

Copy both the macro (`ExampleAna_macro.C`) and its ‘`.h`’ header file (`vars.h`) to your working area. You’ll need to edit the file name so it accesses a BlipAna output TTree file created in the steps above.

To run the macro,

```bash
root -l MacroExample.C
```

It will create an output file (plots.root) containing a few histograms showing the YZ locations of reconstructed blips, the number of blips found per event, their energy distribution, energy resolution, and the total sum of energy deposited per event. The image below is a screenshot of the TBrowser, which can be opened by doing

```
root -l plots.root
> TBrowser b
```

I recommend using ‘scp’ to move this file to your local machine before looking at plots since using the TBrowser over the GPVMs can be painfully slow. For example, `scp wforeman@dunegpvm01.fnal.gov:/exp/dune/path/to/plots.root .`

![image](https://github.com/user-attachments/assets/7907147b-464e-4f57-9aa8-ae18138e60ad)



# Integrating BlipReco into an existing LArSoft module

Let's say you already have a working LArSoft reconstruction or analysis module, and would like to directly embed the blip reconstruction algorithm into it to get access to blips in the event. 

1. In the subdirectory where your module lives, add the BlipRecoAlg library to your existing list of module libraries in CMakeLists.txt:
    ```
    set(  MODULE_LIBRARIES 
                     ...
                     ...
                     dune_BlipRecoAlg
    )
    ```

2. Source this header file at the top of your module:
    ```cpp
    #include "dunereco/BlipRecoDUNE/Alg/BlipRecoAlg.h"
    ```

3. Inside the class declaration, create an instance of the algorithm object:
    ```cpp
    class MyAnalyzer : public art::EDAnalyzer
    {
      public:
      ...

      private:

      blip::BlipRecoAlg  fBlipAlg;
      ...
    ```

4. Initialize the object at the constructor:
    ```cpp
    MyAnalyzer::MyAnalyzer(fhicl::ParameterSet const& pset) : 
      EDAnalyzer(pset)
      fBlipAlg ( pset.get<fhicl::ParameterSet>("BlipAlg") )
    {
      ...
      ...
    ```

5. In the fhicl file for your module, source the blip configuration fcl blipreco_configs.fcl and add a ParameterSet called "BlipAlg":
    ```cpp
    #include "blipreco_configs.fcl" 
    physics.analyzers.myanalyzer.BlipAlg: @local::dune_blipalg
    ```

    This is also the place where you will set custom blip reconstruction settings to suit your specific needs, for example,
    ```
    physics.analyzers.myanalyzer.BlipAlg.MaxWiresInCluster: 20 #default is 15
    ```

6. Now, somewhere inside your main analyze() or produce() function, tell the alg to run blip reconstruction:
    ```cpp
    fBlipAlg.RunBlipReco(evt);
    ```

    This command passes a pointer to the `art::Event` to BlipRecoAlg, which then does everything automatically. The algorithm will create a vector of "blip" objects, which are a special data type `blipobj::Blip`, defined in the file ubreco/BlipReco/Utils/BlipUtils.h. The available information contained within each blip is shown below:
   ```cpp
    struct Blip {

    int       ID              = -9;         // Blip ID / index
    bool      isValid         = false;      // Blip passes basic checks
    int       Cryostat        = -9;         // Cryostat
    int       TPC             = -9;         // TPC
    int       NPlanes         = -9;         // Num. matched planes
    int       MaxWireSpan     = -9;         // Maximum span of wires on any plane cluster
    float     Charge          = -9;         // Charge on calorimetry plane
    float     ChargeCorr      = -9;         // Charge on calorimetry plane (lifetime corrected)
    float     Energy          = -999;       // Energy (const dE/dx, fcl-configurable)
    float     EnergyCorr      = -999;       // Energy following SCE + lifetime correction
    float     DriftTick       = -999;       // Readout time corrected for trigger [ticks]
    float     Time            = -999;       // Drift time [us]
    float     ProxTrkDist     = -9;         // Distance to cloest track
    int       ProxTrkID       = -9;         // ID of closest track
    bool      inCylinder      = false;      // Is it in a cone/cylinder region?
    int       TouchTrkID      = -9;         // Track ID that blip touches (ie, delta rays)

    TVector3  Position;                     // 3D position
    TVector3  PositionSCE;                  // 3D position following SCE spatial correction
    float     SigmaYZ         = -9.;        // Uncertainty in YZ intersect [cm]
    float     dX              = -9;         // Equivalent length along drift direction [cm] 
    float     dYZ             = -9;         // Approximate length scale in YZ space [cm]

    // Plane/cluster-specific information
    blipobj::HitClust clusters[kNplanes];

    // Truth-matched energy deposition
    blipobj::TrueBlip truth;
    ```

    The `clusters` object (of type `blipobj::HitClust`) encodes plane-specific information about each blip, like the number of wires per plane, maximum amplitude of the hits per each plane cluster, etc.  The `truth` object (of type `blipobj::TrueBlip`) encodes information about the MCParticle that contributed the most charge to the blip. More information about these can be found in `BlipRecoDUNE/Utils/DataTypes.h`.
