## PET_Siemens_send2wad

Tool to be used in conjunction with the [PT_BiographParser](https://github.com/MedPhysQC/PT_BiographParser) factory module.

Installation on the PET-CT acquisition pc should be performed as administrator:
* create the folder C:\Somaris\service\xml\report\Wad_Python_Script_PET
* copy the files File2DicomSend.exe and config.ini to this folder
* create a windows scheduled task for running this executable at a desired moment (e.g. at windows startup, at logon or fixed time at night)