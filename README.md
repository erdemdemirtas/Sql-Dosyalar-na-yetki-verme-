takeown /F "C:\Mikro\v16xx" /R /D Y
icacls "C:\Mikro\v16xx" /setowner "Everyone" /T

Öğelerin sahipliğini Everyone yapma

icacls "C:\Mikro\v16xx" /grant "Everyone:(OI)(CI)F" /T
Öğelere Everyone yetkisi verme

Powershell de yönetici olarak çalıştırıp kodları çalıştırmak gerekli
