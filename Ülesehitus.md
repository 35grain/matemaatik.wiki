# Klassijaotus
## Tehted (kasutavad olulisel määral juhuslikkust):
* Equation (tehete ülemklass)
  * Add (genereerib suvalise liitmise)
  * Subtract (genereerib suvalise lahutamise)
  * Multiply (genereerib suvalise korrutamise)
  * Divide (genereerib suvalise jagamise)
  * Exponentiate (genereerib suvalise astendamise - sh ruut või kuup)
  * Random (genereerib taustal suvalise tehte, kasutus sama nagu iga teise tehte puhul)
  * EquationTest (tehteklasside testimiseks)

Iga tehte klassi puhul on kasutusel järgnevad olulisemad meetodid:
* generateVars(int upperLimit, int lowerLimit) - kutsutakse välja klassi konstruktoris ning genereerib tehteks sobivad tegurid etteantud vahemikus
* getSolution() - tagastab eelnevalt genereeritud tegurite põhjal tehte õige vastuse
* toString() - tagastab tehte inimloetaval kujul sõnena (nt "8 ÷ 4")

## Androidi rakenduse "tegevused":
* MainActivity (kuvatakse esimesena rakenduse käivitamisel, kuvab viitasid tehete menüüsse ja rakenduse Info vaatesse)
* InfoActivity (kuvab rakenduse kohta teavet)
* ExerciseMenuActivity (kuvab saadaval olevad tehted)
* ExerciseActivity (kuvab genereeritud tehteid ja koordineerib sisestatud vastuse õigsuse kontrolliga seotud tegevusi ning arvutab ja kuvab skoori)
* ExerciseScoreActivity (kuvab harjutussessiooni lõpus saavutatud tulemusi)
* ExerciseSettingsActivity (kuvab tehete seaded - raskusaste jms)

Olulisemad meetodid:
* onCreate(Bundle savedInstanceState) - käivitub vaate sisse laadimisel ja pannakse paika stiilis määratud paigutus ja käitumine
* onClick(View v) - nt nupule "klõpsates" kuulari kaudu käivitab edasised käsklused (nt järgmisesse vaatesse liikumiseks meetodi)
* openInfo(), openExerciseMenu(), toScorePage() jt - käivitavad valitud järgmise vaate "tegevuse"
* onBackPressed() - tegevused "tagasi" nupule vajutades
* backToLastPage() - naaseb eelnevasse vaatesse
* setSingleEvent(Gridlayout exerciseGrid) - tuvastab gridlayoutis vajutatud viidet ülesandele
* validateAnswer() - tuvastab kasutaja sisendi õigsuse või olemasolu ning tagastab vastava tõeväärtuse
* checkAnswer(int userAnswer) - validateAnswer() abil tuvastab sisendi õigsuse ning kontrollib kas vastus on õige
* nextExercise() - meetodi checkAnswer() abil kontrollib sisendi õigsust ning vastavalt sellele lisab/lahutab skoori, vahetab ülesannet või lõpetab ülesande
* scoreSaving(boolean saveScore, SharedPreferences sp, int score) - salvestab uue parima tulemuse
* difficultyUpperLower(int level) - annab tehte tarvis vastavad tegurite piirid
* typeOfExercise(String userClickedInMenu, int upperLimit, int lowerLimit) - annab vastavalt valikule tehte
* onProgressChanged(SeekBar seekBar, int progress, boolean fromUser) - meetod tehete arvu ja raskuse määramiseks
* lisaks teised sarnase otstarbega meetodid