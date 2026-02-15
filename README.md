# Fotopuzzle 🧩
Jedná se o dvourozměrnou hrou, jejímž cílem je seskládat výsledný obrázek pomocí jednotlivých dílků, které do sebe zapadají pouze jediným správným způsobem. V nastavení aplikace má uživatel možnost zvolit fotografii a také obtížnost. Podle zvolené obtížnosti se vytvoří počet dílků z vybrané fotografie, které se poté zobrazí v aplikaci. Při zahájení hry bude hráči odstartován čas a odpočítáváno skóre, které se po skončení hry zobrazí uživateli pouze v případě správného řešení. V průběhu hry může hráč také sledovat průběžný čas nebo využít nápovědu (zobrazení obrázku). Hratelnost hry není pro hráče nijak náročná, jelikož hra nabízí i stručně vysvětlený návod.

![Fotopuzzle - ukázka aplikace](https://github.com/user-attachments/assets/7857765e-5116-4149-ae2d-fbda7b77dd6d)


## Struktura aplikace
1.  _**Nastavení**_
    - Uživatel si může vybrat fotografii buď z nabídky, nebo ze svého počítače, a rovněž nastavit obtížnost hlavolamu
    - Podle zvolené obtížnosti se vytvoří počet dílků z vybrané fotografie, které se následně zobrazí v aplikaci
      
2.  _**Herní scéna**_
    - Sestavení celého obrázku s pomocí dílčích vygenerovaných částic

        | Funkce        | Popis                                    |
        |---------------|------------------------------------------|
        | Spuštění času | Při dotyku libovolné částice             |
        | Nápověda      | Zobrazí výsledný obrázek na určitou dobu |
        | Návod         | Stručný popis a ovládání hry             |
  
3.  _**Zobrazení výsledku hry**_
      - Při správném složení hlavolamu bude zobrazeno skóre s pomocí efektu
      - V případě prohry nejsou uživateli poskytnuty informace o průběhu hry, ale animace stále probíhá
