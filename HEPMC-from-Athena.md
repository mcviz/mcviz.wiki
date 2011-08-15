Here is a joboption fragment which will dump the first 10 events from `AOD.pool.root` and save them into `events.hepmc`.

    from AthenaCommon.AppMgr import ServiceMgr
    import AthenaPoolCnvSvc.ReadAthenaPool
    ServiceMgr.EventSelector.InputCollections = ["AOD.pool.root"]

    from AthenaCommon.AlgSequence import AlgSequence
    job = AlgSequence()

    from McParticleTools.McParticleToolsConf import HepMcWriterTool
    from McParticleAlgs.McParticleAlgsConf   import GenEventAsciiWriter
    McWriter = HepMcWriterTool(McEvents="GEN_EVENT", Output="events.hepmc")
    job += GenEventAsciiWriter(McWriter=McWriter, OutputLevel=INFO)

    theApp.EvtMax = 10