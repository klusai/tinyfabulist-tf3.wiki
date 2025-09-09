### 1\. Strategia BPE (Byte-Pair Encoding)

-   **Idee de bază**: pornește de la caractere individuale și face **îmbinări succesive** ale celor mai frecvente perechi.
    
-   Ex.:
    
    -   Corpus inițial: `c o p i l u l u i`
        
    -   Dacă `lu` apare des → îl fuzionează în `lu`.
        
    -   Dacă `copi` apare des → îl fuzionează în `copi`.
        
-   La final obții un vocabular de sub-cuvinte.
    
-   **Proprietăți**:
    
    -   Greedy → alege mereu cele mai frecvente perechi, fără să refacă deciziile.
        
    -   Rezultatul e **determinist**: fiecare cuvânt are o singură segmentare.
        
    -   Avantaj: produce tokeni mari pentru cuvinte frecvente → secvențe mai scurte.
        
    -   Dezavantaj: pentru limbi cu multe flexiuni (Română), poate tăia radical un cuvânt necunoscut în bucăți mici și inconsecvente.
        

* * *

### 2\. Strategia Unigram

-   **Idee de bază**: pornește de la un vocab mare de candidate sub-cuvinte și antrenează un **model probabilistic**.
    
-   La fiecare pas elimină tokenii care aduc puțină probabilitate și păstrează doar subsetul optim.
    
-   La segmentare: un cuvânt poate fi descompus în **mai multe moduri posibile**, iar algoritmul alege segmentarea cu probabilitate maximă.
    
-   Ex.:
    
    -   `copilului` poate fi:
        
        -   `copil` + `ului`
            
        -   `co` + `pilului`
            
    -   Modelul alege varianta care explică mai bine datele.
        
-   **Proprietăți**:
    
    -   Nu e greedy, folosește un criteriu probabilistic.
        
    -   Suportă **regularizare** (alege segmentări alternative în timpul antrenării → mai robust).
        
    -   Generalizează mai bine la forme rare/nevăzute.
        

* * *

## 3\. De ce Unigram e benefic pe Română

Româna = limbă **flexionară** → multe terminații și forme derivate:

-   `copil` → `copilul`, `copilului`, `copiilor`, `copiii`.
    
-   `merge` → `merg`, `mergem`, `mergeți`, `mergeam`, `mergeasem`.
    

**BPE**:

-   Poate avea token separat pentru `copilului` (un singur token).
    
-   Dar pentru `copiilor` → alt token complet.
    
-   Rezultatul: vocabular încărcat cu forme specifice → slabă generalizare.
    

**Unigram**:

-   Tinde să păstreze rădăcina `copil` + sufixele `-ul`, `-ului`, `-ilor`.
    
-   Modelul recunoaște structura morfologică → poate înțelege mai bine flexiunile.
    
-   Dacă întâlnește un cuvânt nou, îl poate compune din rădăcină + sufixe deja cunoscute.
    

* * *

4\. Avantaj practic

-   **BPE** = secvențe mai scurte, dar modelul nu “învață” flexiunea → trebuie să memoreze fiecare formă.
    
-   **Unigram** = secvențe puțin mai lungi, dar cu generalizare mai bună → modelul învață regulile morfologice implicite.
    

* * *

## ✅ **Concluzie**:

-   **BPE** = eficiență la nivel de tokeni (mai puțini), dar slab la morfologie.
    
-   **Unigram** = secvențe ceva mai lungi, dar **mult mai potrivită pentru limbi flexionare** precum româna, pentru că surprinde rădăcini + afixe.
    

## **Alegem Unigram fiindca:**

-   **Dacă antrenezi un model mic/mediu (<1B parametri)**:
    
    -   Diferența poate fi vizibilă → Unigram produce vocabular mai „morfologic”, ceea ce ajută la coerență și la generarea de forme corecte.
        
    -   Adică nu doar înțelege că `copilului` e valid, dar poate și să inventeze corect `copiilor`.
        
-   **Dacă antrenezi un model foarte mare (peste 7B parametri)**:
    
    -   Diferența devine mai mică → modelul are suficientă capacitate încât să învețe și cu BPE.
        
    -   BPE oferă avantaj de viteză (mai puțini tokeni).