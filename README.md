# 🌀 Constructor del Rectangle de Fibonacci · PCMAT (PD6)

Aplicació web educativa i interactiva dissenyada per a l'alumnat de Cicle Superior d'Educació Primària (5è i 6è) dins del marc de la **Proposta Didàctica 6: "Fibonacci a la natura"** del programa **PCMAT (Pensament Computacional i Matemàtiques)**.

Aquesta eina acompanya el pas dels patrons numèrics a la geometria i l'observació de l'entorn (Tasques 4 i 5 de la proposta), permetent manipular peces, traçar l'espiral de Fibonacci pas a pas, experimentar amb la secció àuria i descobrir com s'organitzen les formes a la natura, l'art i el cos humà.

## ✨ Funcionalitats principals

L'aplicació s'organitza en **4 espais interactius** pensats per a l'exploració autònoma i la descoberta guiada a l'aula:

1. **🧩 Taulell Lliure (Manipulació i Encaix)**

   * Safata de peces amb els quadrats de la successió de Fibonacci (`1, 1, 2, 3, 5, 8, 13, 21`).

   * Arrossegament i encaix magnètic sobre una quadrícula de `36 × 23` unitats.

   * Eines per dibuixar un quart de circumferència dins de cada quadrat, girar-lo `90°` per enllaçar l'espiral, visualitzar el vèrtex on punxar el compàs i activar/desactivar les mesures de costat (`c`) i àrea (`A`).

2. **📐 Construcció Guiada i Registre de Dades**

   * Generació progressiva del rectangle de Fibonacci (fins a 10 quadrats) i traçat de l'espiral arc a arc (`+1 Arc` / `-1 Arc`).

   * **Guia visual del compàs:** indica amb punts vermells i radis discontinus el vèrtex exacte on s'ha de punxar el compàs per traçar cada quart d'arc.

   * **Taula de registre en temps real:** calcula la mida del rectangle resultant, el costat, l'àrea de cada quadrat, la suma acumulada d'àrees i la longitud de cada tram de l'espiral ($L = \frac{\pi \cdot c}{2}$).

3. **✨ Proporció i Secció Àuria (**$\Phi \approx 1,618$**)**

   * **Del rectangle de Fibonacci al Rectangle d'Or:** comparador dinàmic que mostra com la divisió entre el costat llarg i el curt s'apropa a $1,618$.

   * **Laboratori de la Secció Àuria:** simulador interactiu per tallar una barra de 100 cm i comprovar quan es compleix la proporció àuria ($61,8\text{ cm}$ i $38,2\text{ cm}$).

   * **Simulador de l'Angle d'Or (**$137,5^\circ$**):** permet fer créixer fulles pas a pas girant $137,5^\circ$ per observar com les plantes maximitzen la llum sense fer-se ombra (connexió directa amb la Tasca 5).

4. **🌿 Natura, Art i Cos Humà (Explorador Visual)**

   * Galeria interactiva amb superposició activable de la guia matemàtica (rectangle, quadrats, espirals o proporcions) sobre 9 exemples reals:

     * **Natura:** Closca de Nàutil, llavors del gira-sol (`13` i `21` espirals), escates d'una pinya (`8` i `13` espirals) i galàxia espiral.

     * **Art i Arquitectura:** Partenó d'Atenes, *La Gran Ona de Kanagawa* (Hokusai) i la Torre Eiffel.

     * **El nostre cos:** L'orella humana i les proporcions dels ossos del dit índex (`2, 3, 5, 8`).

## 🎯 Vinculació curricular (PCMAT · PD6)

* **Nivell educatiu:** Cicle Superior de Primària (5è i 6è).

* **Sentits matemàtics treballats:** Sentit algebraic (patrons i regularitats), sentit espacial (quadrats, enrajolats, rotacions i girs), sentit de la mesura (longituds, àrees i angles) i sentit numèric.

* **Competències específiques:** Resolució de problemes, raonament i prova, connexions matemàtiques i comunicació i representació.

## 🚀 Ús i desplegament

Aquest projecte està desenvolupat en **un únic fitxer autocontingut (`rectangle_fibonacci.html`)** sense dependències externes ni necessitat de servidor:

1. Descarrega o clona aquest repositori.

2. Obre el fitxer `rectangle_fibonacci.html` amb qualsevol navegador web modern (Chrome, Firefox, Edge, Safari) o activa **GitHub Pages** a la configuració del repositori per compartir-ne l'enllaç directe amb l'alumnat.

3. Totalment adaptat per a pissarres digitals interactives (PDI), tauletes tàctils i ordinadors.

## 📄 Autoria i llicència

* **Creat amb IA per Aurora Pelejà** – Mentoria PCMAT.

* Material de suport basat en la *Proposta Didàctica 6: Fibonacci a la natura* (Programa PCMAT, Departament d'Educació i Formació Professional).
