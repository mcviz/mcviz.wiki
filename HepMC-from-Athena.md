Here is a joboption fragment which will dump the first 10 events from `EVNT.pool.root` and save them into `events.hepmc`. You should run this on the EVNT dataset.

    from AthenaCommon.AppMgr import ServiceMgr
    import AthenaPoolCnvSvc.ReadAthenaPool
    ServiceMgr.EventSelector.InputCollections = ["EVNT.pool.root"]

    from AthenaCommon.AlgSequence import AlgSequence
    job = AlgSequence()

    from McParticleTools.McParticleToolsConf import HepMcWriterTool
    from McParticleAlgs.McParticleAlgsConf   import GenEventAsciiWriter
    McWriter = HepMcWriterTool(McEvents="GEN_EVENT", Output="events.hepmc")
    job += GenEventAsciiWriter(McWriter=McWriter, OutputLevel=INFO)

    theApp.EvtMax = 10

### Note:
GenEventAsciiWriter and HepMcWriterTool were removed from McParticleAlgs-00-08-00 and McParticleTools-00-18-00 respectively. They are back in McParticleAlgs-00-09-00 and McParticleTools-00-19-00, so you may checkout these tags if your release is missing these tools.
See https://svnweb.cern.ch/cern/wsvn/atlasoff/PhysicsAnalysis/TruthParticleID/McParticleAlgs/trunk/ChangeLog and https://svnweb.cern.ch/cern/wsvn/atlasoff/PhysicsAnalysis/TruthParticleID/McParticleTools/trunk/ChangeLog.