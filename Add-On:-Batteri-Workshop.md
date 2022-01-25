# Formål
Formålet med batterimålings udvidelsen til autonome kørertøjer er det følgende:
Eleverne skal danne en viden og forståelse for, hvordan et batteris spænding falder når det bliver brugt. De skal igennem workshoppen arbejde med spændings deler formlen, hvilket skal give et indblik i, hvordan man helt analogt kan aflæse batteriet spænding ved brug af modstande og LED'er. Dertil skal det også vises hvordan man kan aflæse det digitalt via en Arduino. Dette er specielt nyttigt i nytidens højteknologiske samfund, hvor elektronik og batterier bliver brugt mere hyppigt. For firmaer som Tesla er det yderst vigtigt at de kender til hvor meget batteri der er tilbage i bilerne, så førren ikke kommer til at løbe tør midt på motorvejen.

# Viden
Under denne workshop skal eleverne stifte bekendskab med:
1. Hvordan man i praksis bruger en spændings deler
2. Beregne modstande i en spændings deler der opfylder bestemte krav
3. Aflæse modstandes størrelse ud fra deres farvekode
4. Basal kodning til aflæsning af digital input

# Forberedelse til workshop
Før workshoppen er det vigtigt for alle ambassadører at gøre sig selv bekendt med formler tilhørende spændings deler. Generelt er det vigtigt at ambassadørerne har kendskab til, hvordan en batteriafladnings kurve ser ud samt, hvordan den fungere i sammenhæng med spændings deleren. Er man i tvivl om hvordan kredsløbet fungere kan der her henvises til det pågældende kredsløb, her skal man forstå alle funktionerne, så man ikke virker ukendt med emnet.  
Det kan være en god ide at gøre følgende:
1. Øve sig på formlerne, det vil sige at lave et par opgaver der passer til det som bliver lavet af eleverne
2. Tage bilen med hjem, så man kan teste sine formler på en faktisk printplade.
3. Hvis man er i tvivl om nogle funktioner i forbindelse med denne udvidelse, og ikke kan finde hjælp i kredsløbs schematic kan man kontakte andre ambassadører eller til Tobias Weile (Ham der stod for udvidelsen)

Når batteriet er på:
70% strøm er spændingen 7.16V
50% strøm er spændingen 7.06V
20% strøm er spændingen 6.79V

Gennem spændings deleren er det:

![Batteri Workshop Calculation](https://raw.githubusercontent.com/sdutek/sducar_files/main/batteri_work.png)


* 70%=5.151V
* 50%=5.079V
* 20%=4.885V
