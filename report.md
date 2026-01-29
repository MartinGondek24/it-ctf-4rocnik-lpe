# Zpráva o zranitelnosti

Útok fungoval díky sudoers záznamu `(spravce) NOPASSWD: /usr/bin/zip`, který umožňuje spustit program `zip` s právy uživatele `spravce`.
Volby `-T` (test integrity archivu) a `-TT` (nahrazení unzip příkazu vlastním příkazem) umožnily spustit `cat /home/spravce/.flag` v kontextu privilegovaného uživatele, protože subprocess unzip běží se stejnými právy jako zip.
Jako administrátor bych tuto zranitelnost odstranil odebráním zipu ze sudoers, přidáním tagu `NOEXEC:` (`NOEXEC: /usr/bin/zip`) nebo použitím AppArmor/SELinux profilu omezujícího spouštění podprocesů.
