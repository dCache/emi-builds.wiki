# External dependencies

### Python packages

* distutils
    * available, but deprecated upstream: https://docs.python.org/3/library/distutils.html#module-distutils
* python-GridMon (source: https://github.com/dCache/emi-builds/wiki/Revisiting-SRM-probes, seems abandoned since 2 years)
    * probe.MetricGatherer (as base class)
    * utils.parse_uri()
    * gridutils.get_lcg_util_gfal_ver()
    * gridutils.query_bdii()
* lcg_util (source unclear)
    * lcg_util.lcg_cp3()
    * lcg_util.lcg_del4()
* gfal (source unclear)
    * gfal.gfal_init()
    * gfal.gfal_internal_free()
    * gfal.gfal_ls()
    * gfal.gfal_get_results()

# Nagios probes

* org.sam.SRM-probe
    * GetSURLs
        * gridmon.query_bdii
    * LsDir
       * gfal.gfal_init()
       * gridmon.get_lcg_util_gfal_ver()
       * gfal.gfal_ls()
       * gfal.gfal_internal_free()
    * Put
        * lcg_util.lcg_cp3()
        * gridmon.utils.to_retcode()
    * Ls
        * gfal.init()
        * gfal.internal_free()
        * gfal.gfal_ls()
        * gfal.gfal_get_results()
    * GetTURLs
        * lcg-gt()
        * gridmon.utils.to_retcode()
    * Get
        * lcg_util.lcg_cp3()
    * Del
        * lcg_util.lcg_del4()
    * All

# Previous maintainers / contacts

* Christian Bernardt
* Karsten Schwank
* From src/SRM-probe: Konstantin Skaburskas <konstantin.skaburskas@cern.ch>, CERN, SAM (Service Availability Monitoring)