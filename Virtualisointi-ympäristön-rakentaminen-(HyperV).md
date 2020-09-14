# Virtualisointiympäristön rakentaminen.

## Asennetaan kaksi Windows Server 2019 konetta.

### HW01 --> Windows Server 2019 (Graafisella käyttöliittymällä) 

VMWare asetuksista ``options``-välilehdeltä ``BIOS`` käyttöön. 

Koneen verkkoasetukset muokataan.

| IP --> 192.168.196.10 |

| GW --> 192.168.196.2 |

Koneeseen Asennetaan Active Directory Domain Services.
Luodaan uusi "metsä" ``firma.intra``


## HV01 ADDS-Skripti:

#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "firma.intra" `
-DomainNetbiosName "FIRMA" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true


Salasanaksi: ``Q2werty``

Koneen nimeksi vaihdetaan ``HW01``


### HV02 --> Windows 2019 Server (CORE-versio)

Samoin VMWare asetuksista ``BIOS`` käyttöön.

IP --> 192.168.196.20
GW --> 192.168.196.2

Kone liitetään Domainiin: ``firma.intra`` ja koneen nimeksi vaihdetaan HV02.






