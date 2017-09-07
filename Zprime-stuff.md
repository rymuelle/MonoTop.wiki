Copy from brazos to eos:

on lpc:

    voms-proxy-init --voms cms
    bash
    gfal-copy -r  -t 18000 srm://srm.brazos.tamu.edu:8443/srm/v2/server?
    SFN=/fdata/scratch/mexanick/z_ll_012jets_matched/Events srm://cmseos.fnal.gov:8443/srm/v2/server?
    SFN=/eos/uscms/store/user/rmueller/Zp_samples/z_ll_012jets_matched
    exit
    eosls /store/user/rmueller

Get off lpc:

     xrdcp root://cmseos.fnal.gov//store/user/rmueller/200GeV.root root://cmseos.fnal.gov//store/user/rmueller/Zp_samples
