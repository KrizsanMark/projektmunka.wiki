<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Arpad-haz</title>
    <script src="./kiralyok.js"></script>
</head>

<body class="body">
    
    <div class="navbar">
        <div class="dropdown">
            <button class="dropbtn">850-1000 év
                <i class="fa fa-caret-down"></i>
            </button>
            <div class="dropdown-content">
                <a href="#almos">Álmos vezér</a>
                <a href="#arpad">Árpád nagyfejedelem</a>
                <a href="#zolta">Zolta nagyfejedelem</a>
                <a href="#falicsi">Falcsi nagyfejedelem</a>
                <a href="#taksony">Taksony nagyfejedelem</a>
                <a href="#geza">Géza nagyfejedelem</a>
                <a href="#istvan">István király</a>
            </div>
        </div>
        <div class="dropdown">
            <button class="dropbtn">1000-1116 év
                <i class="fa fa-caret-down"></i>
            </button>
            <div class="dropdown-content">
                <a href="#szIstvan">Szent István</a>
                <a href="#peter">Péter magyar király</a>
                <a href="#samuel">Aba Sámuel</a>
                <a href="#2peter">Péter magyar király(Másodjára)</a>
                <a href="#andras">I. András</a>
                <a href="#bela">I. Béla</a>
                <a href="#salamon">Salamon</a>
                <a href="#geza">I. Géza</a>
                <a href="#laszlo">Szent László</a>
                <a href="#kalman">Könyves Kálmán</a>
            </div>
        </div>
        <div class="dropdown">
            <button class="dropbtn">1116-1301 év
                <i class="fa fa-caret-down"></i>
            </button>
            <div class="dropdown-content">
                <a href="#2.istvan">II. István</a>
                <a href="#2.bela">II. (vak) Béla</a>
                <a href="#2.geza">II. Géza</a>
                <a href="#3.istvan">III. István</a>
                <a href="#3.bela">III. Béla</a>
                <a href="#1.bela">I. Béla</a>
                <a href="#imre">Imre</a>
                <a href="#3.laszlo">III. László</a>
                <a href="#2.andras">II. András</a>
                <a href="#4.bela">IV. Béla</a>
                <a href="#5.istvan">V. István</a>
                <a href="#4.kunlaszlo">IV. (Kun) László</a>
                <a href="#3.andras">III. András</a>
            </div>
        </div>
    </div>
    <div style="text-align: center;">
        <h1>Árpád-ház történelme</h1>
        <hr>
        <img src="./850-1000/arpadhaz.png" alt="">
    </div>
    <hr>
    <div id="almos" style="text-align: center;">
        <button onclick="iűnfok()">információk</button>
        <h2>Álmos Vezér</h2>
        <img src="./850-1000/almos.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 9. század közepe</p>
        <p>Uralkodása vége: 895 körül</p>
        <p>Apja Ügyek vagy Előd (esetleg Levedi), anyja Emese volt. Anonymus szerint a hét vezér egyike.</p>
    </div>
</div>  
    <hr>
    <div id="arpad" style="text-align: center;">
        <button onclick="infok()">információk</button>
        <h2>Árpád Nagyfejedelem</h2>
        <img src="./850-1000/arpad.jpg" alt="" height="200px" width="200px">
        <div id="div" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 895 körül</p>
        <p>Uralkodása vége: 907 körül</p>
        <p>Álmos vezér fia, a magyarok fejedelme a honfoglalás idején. Egyes vélemények alapján nem fejedelem, hanem
            valódi méltósága gyula volt. Kézai Simon szerint a hét vezér egyike.</p>
    </div>

    <hr>
    <div id="zolta" style="text-align: center;">
        <button  onclick="onfok()">információk</button>
        <h2>Zolta Nagyfejedelem</h2>
        <img src="./850-1000/zolta.jpg" alt="" height="200px" width="200px">
        <div id="dav" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 907 körül</p>
        <p>Uralkodása vége: 947 körül</p>
        <p>Árpád fejedelem legkisebb fia. Neve ismert még Zsolt és Solt alakváltozatban is. A Magyar Fejedelemség második fejedelme, ám egyes vélemények szerint uralkodását Anonymus alaptalanul állította.</p>
    </div>
    <hr>
    <div id="falicsi" style="text-align: center;">
        <button  onclick="iknfok()">információk</button>
        <h2>Falicsi Nagyfejedelem</h2>
        <img src="./850-1000/falcsi.jpg" alt="" height="200px" width="200px">
        <div id="divs" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 947 körül</p>
        <p>Uralkodása vége: 955 körül</p>
        <p>Árpád fejedelem unokája, Jutocsa fia. Nevének másik alakváltozata: Fajsz. Uralkodásáról csak
            Bíborbanszületett Konstantin De administrando imperio című műve tesz említést, máshol erről nem írnak.</p>
    </div>
    <hr>
    <div id="Taksony" style="text-align: center;">
        <button  onclick="unfok()">információk</button>
        <h2>Taksony Nagyfejedelem</h2>
        <img src="./850-1000/taksony.jpg" alt="" height="200px" width="200px">
        <div id="dov" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 955 körül</p>
        <p>Uralkodása vége: 972 körül</p>
        <p>Zolta fejedelem fia. Feltehetően az augsburgi csata után vette át a hatalmat, miután a magyar csapatok
            vereséget szenvedtek a német seregtől (ekkor értek véget a kalandozások nyugaton).</p>
    </div>
    <hr>
    <div id="geza" style="text-align: center;">
        
        <button  onclick="ilnfok()">információk</button>
        <h2>Géza Nagyfejedelem</h2>
        <img src="./850-1000/geza.jpg" alt="" height="200px" width="200px">
        <div id="divb" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 972 körül</p>
        <p>Uralkodása vége: 997 körül</p>
        <p>Taksony fejedelem fia. Ő indította el azt a folyamatot, melynek során az ország nyugati típusú királysággá
            szerveződött át.</p>
    </div>
    <hr>
    <div id="istvan" style="text-align: center;">
             <button  onclick="enfok()">információk</button>
        <h2>István Király</h2>
        <img src="./850-1000/istvan.jpg" alt="" height="200px" width="200px">
        <div id="dive" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 997 körül</p>
        <p>Uralkodása vége: 1000. december 25.</p>
        <p>Géza fejedelem és Sarolt fejedelemasszony fia. Vajk néven született, az István nevet a keresztségben kapta. 1000 karácsonyán vagy 1001. január 1-jén királlyá koronáztatta magát, ezzel létrejött a Magyar Királyság.
        </p>
    </div>
    <hr>
    <div id="szIstvan" style="text-align: center;">
        <button  onclick="irnfok()">információk</button>
        <h2>Szent Istvan</h2>
        <img src="./1000-1116/1.istvan.jpg" alt="" height="200px" width="200px">
        <div id="dlv" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1000. december 25.</p>
        <p>Uralkodása vége: 1038. augusztus 15.</p>
        <p>A keresztény magyar állam megteremtője, egyben első királya. Szentté avatására 1083-ban került sor.</p>
    </div>
    <hr>
    <div id="peter" style="text-align: center;">
        <button  onclick="ipnfok()">információk</button>
        <h2>Péter magyar Király</h2>
        <img src="./1000-1116/peter.jpg" alt="" height="200px" width="200px">
        <div id="divp" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1038. augusztus 15.</p>
        <p>Uralkodása vége: 1041 szeptembere</p>
        <p>I. István király unokaöccse, Ottone Orseolo fia. Mivel döntéshozatalai során mellőzte a magyar főurakat a saját, külföldi híveivel szemben, 1041-ben elűzték az országból.</p>
    </div>
    <hr>
    <div id="samuel" style="text-align: center;">
        <button  onclick="ienfok()">információk</button>
        <h2>Aba Sámuel</h2>
        <img src="./1000-1116/samuel.jpg" alt="" height="200px" width="200px">
        <div id="dol" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1041 szeptembere</p>
        <p>Uralkodása vége: 1044. július 5.</p>
        <p>I. István király húgának férje, az Aba nemzetség tagja. Az első választott magyar király. A ménfői csata során vesztette életét.
        </p>
    </div>
    <hr>
    <div id="2peter" style="text-align: center;">
        <button  onclick="imnfok()">információk</button>
        <h2>Péter magyar király(másodjára)</h2>
        <img src="./1000-1116/peter2.jpg" alt="" height="200px" width="200px">
        <div id="dak" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1044. július 5.</p>
        <p>Uralkodása vége: 1046 szeptembere</p>
        <p>1045-ben Péter jelképesen átadta az országot III. Henrik német-római császárnak, végül 1046-ban András herceg elfogatta és megvakíttatta.
        </p>
    </div>
    <hr>
    <div id="andras" style="text-align: center;">
        <button  onclick="iqnfok()">információk</button>
        <h2>I. András</h2>
        <img src="./1000-1116/1.andras.jpg" alt="" height="200px" width="200px">
        <div id="dqv" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1046 szeptembere </p>
        <p>Uralkodása vége:  1060 decembere</p>
        <p>Taksony fejedelem dédunokája, Vazul herceg fia. 1046-ban a Vata-féle lázadás során megdöntötték Orseolo Péter király uralmát. Nevéhez fűződik a Tihanyi alapítólevél kelte is.
        </p>
    </div>
    <hr>
    <div id="bela" style="text-align: center;">
        <button  onclick="icnfok()">információk</button>
        <h2>I. Béla</h2>
        <img src="./1000-1116/1.bela.jpg" alt="" height="200px" width="200px">
        <div id="dáv" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1060. december 6.</p>
        <p>Uralkodása vége: 1063. szeptember 11.</p>
        <p>I. András király testvére. Az 1061. évi székesfehérvári országgyűlés során leverte az utolsó pogány lázadást az országban. Halálát a ráomló trón okozta 1063-ban Dömösön.
        </p>
    </div>
    <hr>
    <div id="salamon" style="text-align: center;">
        <button  onclick="iánfok()">információk</button>
        <h2>Salamon</h2>
        <img src="./1000-1116/salamon.jpg" alt="" height="200px" width="200px">
        <div id="dyv" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1063. szeptember 11.</p>
        <p>Uralkodása vége: 1074. március 14.</p>
        <p>I. András király és Kijevi Anasztázia királyné fia. Miután nagybátyja, I. Béla király megdöntötte apja hatalmát, német csapatokkal visszatért és visszaszerezte a koronát magának.
        </p>
    </div>
    <hr>
    <div id="geza" style="text-align: center;">
        <button  onclick="iynfok()">információk</button>
        <h2>I. Géza</h2>
        <img src="./1000-1116/1.geza.jpg" alt="" height="200px" width="200px">
        <div id="dév" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1074. március 14.</p>
        <p>Uralkodása vége: 1077. április 25.</p>
        <p>Géza fejedelem és Sarolt fejedelemasszony fia. Vajk néven született, az István nevet a keresztségben kapta. 1000 karácsonyán vagy 1001. január 1-jén királlyá koronáztatta magát, ezzel létrejött a Magyar Királyság.
        </p>
    </div>
    <hr>
    <div id="laszlo" style="text-align: center;">
        <button  onclick="iénfok()">információk</button>
        <h2>Szent László</h2>
        <img src="./1000-1116/1.laszlo.jpg" alt="" height="200px" width="200px">
        <div id="djv" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1077. április 25</p>
        <p>Uralkodása vége: 1095. július 29.</p>
        <p>I. Géza király testvére. Fiúörökös nélkül hunyt el, leánya, Piroska hercegnő II. Ióannész bizánci császár felesége lett. 1192-ben avatták szentté.
        </p>
    </div>
    <hr>
    <div id="kalman" style="text-align: center;">
        <button  onclick="ijnfok()" id="myinfo">információk</button>
        <h2>Könyves Kálmán</h2>
        <img src="./1000-1116/kalman.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1095. július 29.</p>
        <p>Uralkodása vége: 1116. február 3.</p>
        <p>I. Géza király és Loozi Zsófia királyné fia. Meghódította a Horvát és a Dalmát Királyságot. A kor egyik legműveltebb uralkodójának számít.
        </p>
    </div>
    <hr>
    <div id="2.istvan" style="text-align: center;">
        <h2>II. István</h2>
        <img src="./1116-1301/2.istvan.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1116. február 3.</p>
        <p>Uralkodása vége: 	
            1131. március 1.</p>
        <p>Kálmán király és Szicíliai Felícia királyné fia. Trónkövetelő vele szemben apja el nem ismert fia, Borisz Kalamanosz. Fiúutód nélkül hunyt el, ezért örököse unokaöccse, Saul herceg lett.        </p>
    </div>
    <hr>
    <div id="2.bela" style="text-align: center;">
        <h2>II. Béla</h2>
        <img src="./1116-1301/2.bela.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1131. március 1.</p>
        <p>Uralkodása vége: 1141. február 13.</p>
        <p>I. Géza király unokája, Álmos herceg és Kijevi Predszláva hercegné fia. Vaksága okán hitvese, Ilona királyné kormányozta az országot.</p>
    </div>
    <hr>
    <div id="2.geza" style="text-align: center;">
        <h2>II. Géza</h2>
        <img src="./1116-1301/2.geza.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1141. február 13.</p>
        <p>Uralkodása vége: 1162. május 31.</p>
        <p>II. Béla király és Szerbiai Ilona királyné fia. Kiterjedt külpolitikájával és sikeres hadjárataival erősítette az országa befolyását a korabeli Európában.</p>
    </div>
    <hr>
    <div id="3.istvan" style="text-align: center;">
        <h2>III. István</h2>
        <img src="./1116-1301/3.istvan.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1162. május 31.</p>
        <p>Uralkodása vége: 1172. március 4.</p>
        <p>II. Géza király és Kijevi Eufrozina királyné fia. Uralkodását trónviszályok követték, ellenkirályként léptek fel vele szemben nagybátyjai, László és István hercegek.</p>
    </div>
    <hr>
    <div id="3.bela" style="text-align: center;">
        <h2>III. Béla</h2>
        <img src="./1116-1301/3.bela.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1172. március 4.</p>
        <p>Uralkodása vége: 1196. április 23.</p>
        <p>III. István király testvére. Uralkodása az Árpád-kor egyik csúcspontját jelentette a gazdaság és kultúra tekintetében is.</p>
    </div>
    <hr>
    <div id="Imre" style="text-align: center;">
        <h2>Imre</h2>
        <img src="./1116-1301/imre.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1196. április 23.</p>
        <p>Uralkodása vége: 1204. november 30.        </p>
        <p>III. Béla király és Antiókhiai Anna királyné fia. Még apja életében ifjabb királlyá koronázták 1182-ben.</p>
    </div>
    <hr>
    <div id="3.laszlo" style="text-align: center;">
        <h2>III. László</h2>
        <img src="./1116-1301/3.laszlo.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1204. november 30.</p>
        <p>Uralkodása vége: 1205. május 7.</p>
        <p>Imre király és Aragóniai Konstancia királyné fia. Gyermekként koronázták királlyá még apja életében, de mindössze öt éves kora körül váratlanul elhunyt.</p>
    </div>
    <hr>
    <div id="2.andras" style="text-align: center;">
        <h2>II. András</h2>
        <img src="./1116-1301/2.andras.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1205. május 7.        </p>
        <p>Uralkodása vége: 1235. szeptember 21.</p>
        <p>Imre király testvére, III. László király nagybátyja. Uralkodása alatt adták ki 1222-ben az nemesség jogait magába foglaló Aranybullát.</p>
    </div>
    <hr>
    <div id="4.bela" style="text-align: center;">
        <h2>IV. Béla</h2>
        <img src="./1116-1301/4.bela.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1235. szeptember 21.        </p>
        <p>Uralkodása vége: 1270. május 3.</p>
        <p>II. András király és Meráni Gertrúd királyné fia. A tatárjárást követően újjáépítette a Magyar Királyságot, megalapítva többek között a Budavári királyi várat is.</p>
    </div>
    <hr>
    <div id="5.istvan" style="text-align: center;">
        <h2>V. István</h2>
        <img src="./1116-1301/5.istvan.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1270. május 3.        </p>
        <p>Uralkodása vége: 1272. augusztus 6.</p>
        <p>IV. Béla király és Laszkarisz Mária királyné fia. 1262-től ifjabb király apja mellett, és még az ő életében az ország keleti részének de facto független uralkodója.</p>
    </div>
    <hr>
    <div id="4.laszlo" style="text-align: center;">
        <h2>IV. László</h2>
        <img src="./1116-1301/4.laszlo.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1272. augusztus 6.        </p>
        <p>Uralkodása vége: 1290. július 10.</p>
        <p>V. István király és Kun Erzsébet királyné fia. Feleségétől, Anjou Izabella királynétól nem születtek gyermekei.</p>
    </div>
    <hr>
    <div id="3.andras" style="text-align: center;">
        <h2>III. András</h2>
        <img src="./1116-1301/3.andras.jpg" alt="" height="200px" width="200px">
        <div id="dis" class="card"  style="background-color: red; position: relative; width: 1900px;"  >
        <p>Uralkodása kezdete: 1290. július 10.       </p>
        <p>Uralkodása vége: 1301. január 14.</p>
        <p>II. András király unokája, Utószülött István herceg és Morosini Tomasina fia. Az utolsó Árpád-házi magyar királyként „az utolsó aranyágacskának” is nevezik.</p>
    </div>
    <hr>

    <button onclick="topFunction()" id="myBtn" title="Go to top">↑</button>
    <script>

        let mybutton = document.getElementById("myBtn");
        
 
        window.onscroll = function() {scrollFunction()};
        
        function scrollFunction() {
          if (document.body.scrollTop > 20 || document.documentElement.scrollTop > 20) {
            mybutton.style.display = "block";
          } else {
            mybutton.style.display = "none";
          }
        }
        
        function topFunction() {
          document.body.scrollTop = 0;
          document.documentElement.scrollTop = 0;
        }
        </script>
</body>

</html>