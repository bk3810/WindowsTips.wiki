Welcome to the WindowsTips wiki!

Windows PowerSell

Get-ChildItem -Path C:\Windows\system32\* -Include *.msc, *.cpl | Sort-Object -Property Extension | Select-Object -Property Name | Format-Wide -Column 5

irprops.cpl             joy.cpl                 main.cpl                intl.cpl                hdwwiz.cpl
igfxCPL.cpl             inetcpl.cpl             mmsys.cpl               telephon.cpl            timedate.cpl
wscui.cpl               TabletPC.cpl            ncpa.cpl                powercfg.cpl            sysdm.cpl
desk.cpl                bthprops.cpl            Firewall.cpl            appwiz.cpl              taskschd.msc
certmgr.msc             services.msc            secpol.msc              certlm.msc              WmiMgmt.msc
gpedit.msc              WF.msc                  azman.msc               tpm.msc                 DevModeRunAsUserConf...
lusrmgr.msc             diskmgmt.msc            fsmgmt.msc              eventvwr.msc            devmgmt.msc
printmanagement.msc     rsop.msc                comexp.msc              compmgmt.msc            perfmon.msc

