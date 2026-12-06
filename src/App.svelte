<script lang="ts">
    import FlashCard from "./lib/FlashCard.svelte";

    // Define flash cards data structure
    const flashCards = [

        // Words from vergeten.jpg: Français - Néerlandais
        //{ id: 714, question: "l'arbitre m", answer: "de scheidsrechter" },
        //{ id: 715, question: "la source", answer: "de bron" },
        //{ id: 716, question: "le concours", answer: "de wedstrijd" },
        //{ id: 717, question: "accrocher", answer: "iets ophangen" },
        //{ id: 718, question: "il est assis", answer: "hij zit" },
        //{ id: 719, question: "s'asseoir", answer: "zitten" },
        //{ id: 720, question: "être prêt(e) à", answer: "bereid zijn om te" },
        //{ id: 721, question: "chercher (quelqu'un)", answer: "iemand ophalen" },

        // Start here with the words from chap2_ef.jpg and chap2_g.jpg

        //// Chapitre 2 E: Français - Néerlandais
        //{ id: 624, question: "relaxant(e)", answer: "ontspannend" },
        //{ id: 625, question: "passionnant(e)", answer: "boeiend" },
        //{ id: 626, question: "amusant(e)", answer: "vermakelijk" },
        //{ id: 627, question: "ça me plait", answer: "dat bevalt me" },
        //{ id: 628, question: "ça me rend fou", answer: "dat maakt me gek" },
        //{ id: 629, question: "énervant(e)", answer: "irritant" },
        //{ id: 630, question: "nul(le)", answer: "waardeloos" },
        //{ id: 631, question: "affreux/-se", answer: "afgrijselijk" },
        //{ id: 632, question: "garder (quelqu'un)", answer: "op (iemand) passen" },
        //{ id: 633, question: "sortir le chien", answer: "de hond uitlaten" },
        //{ id: 634, question: "ranger ma chambre", answer: "mijn kamer opruimen" },
        //{ id: 635, question: "chanter", answer: "zingen" },
        //{ id: 636, question: "être actif/-ve", answer: "actief zijn" },
        //{ id: 637, question: "être sportif/-ve", answer: "sportief zijn" },
        //{ id: 638, question: "être créatif/-ve", answer: "creatief zijn" },
        //{ id: 639, question: "avoir l'oreille musicale", answer: "muzikaal zijn" },

        //// Chapitre 2 E: Néerlandais - Français
        //{ id: 640, question: "ontspannend", answer: "relaxant" },
        //{ id: 641, question: "boeiend", answer: "passionnant" },
        //{ id: 642, question: "vermakelijk", answer: "amusant" },
        //{ id: 643, question: "dat bevalt me", answer: "ca me plait" },
        //{ id: 644, question: "dat maakt me gek", answer: "ca me rend fou" },
        //{ id: 645, question: "irritant", answer: "enervant" },
        //{ id: 646, question: "waardeloos", answer: "nul" },
        //{ id: 647, question: "afgrijselijk", answer: "affreux" },
        //{ id: 648, question: "op (iemand) passen", answer: "garder (quelqu'un)" },
        //{ id: 649, question: "de hond uitlaten", answer: "sortir le chien" },
        //{ id: 650, question: "mijn kamer opruimen", answer: "ranger ma chambre" },
        //{ id: 651, question: "zingen", answer: "chanter" },
        //{ id: 652, question: "actief zijn", answer: "etre actif" },
        //{ id: 653, question: "sportief zijn", answer: "etre sportif" },
        //{ id: 654, question: "creatief zijn", answer: "etre creatif" },
        //{ id: 655, question: "muzikaal zijn", answer: "avoir l'oreille musicale" },

        //// Chapitre 2 F: Français - Néerlandais
        //{ id: 656, question: "au nord", answer: "in het noorden" },
        //{ id: 657, question: "à l'est", answer: "in het oosten" },
        //{ id: 658, question: "au sud", answer: "in het zuiden" },
        //{ id: 659, question: "à l'ouest", answer: "in het westen" },
        //{ id: 660, question: "lourd(e)", answer: "zwaar" },
        //{ id: 661, question: "léger/-ère", answer: "licht" },
        //{ id: 662, question: "pauvre", answer: "arm" },
        //{ id: 663, question: "riche", answer: "rijk" },
        //{ id: 664, question: "chaud", answer: "warm" },
        //{ id: 665, question: "froid", answer: "koud" },
        //{ id: 666, question: "au printemps", answer: "in de lente" },
        //{ id: 667, question: "en été", answer: "in de zomer" },
        //{ id: 668, question: "en automne", answer: "in de herfst" },
        //{ id: 669, question: "en hiver", answer: "in de winter" },
        //{ id: 670, question: "il pèse", answer: "hij weegt" },
        //{ id: 671, question: "ça marche", answer: "dat werkt" },
        //{ id: 672, question: "la différence", answer: "het verschil" },
        //{ id: 673, question: "timide", answer: "verlegen" },
        //{ id: 674, question: "l'enfant m", answer: "het kind" },
        //{ id: 675, question: "l'adulte m", answer: "de volwassene" },

        //// Chapitre 2 F: Néerlandais - Français
        //{ id: 676, question: "in het noorden", answer: "au nord" },
        //{ id: 677, question: "in het oosten", answer: "a l'est" },
        //{ id: 678, question: "in het zuiden", answer: "au sud" },
        //{ id: 679, question: "in het westen", answer: "a l'ouest" },
        //{ id: 680, question: "zwaar", answer: "lourd" },
        //{ id: 681, question: "licht (van gewicht)", answer: "leger" },
        //{ id: 682, question: "arm", answer: "pauvre" },
        //{ id: 683, question: "rijk", answer: "riche" },
        //{ id: 684, question: "warm", answer: "chaud" },
        //{ id: 685, question: "koud", answer: "froid" },
        //{ id: 686, question: "in de lente", answer: "au printemps" },
        //{ id: 687, question: "in de zomer", answer: "en ete" },
        //{ id: 688, question: "in de herfst", answer: "en automne" },
        //{ id: 689, question: "in de winter", answer: "en hiver" },
        //{ id: 690, question: "hij weegt", answer: "il pese" },
        //{ id: 691, question: "dat werkt", answer: "ca marche" },
        //{ id: 692, question: "het verschil", answer: "la difference" },
        //{ id: 693, question: "verlegen", answer: "timide" },
        //{ id: 694, question: "het kind", answer: "l'enfant" },
        //{ id: 695, question: "de volwassene", answer: "l'adulte" },

        //// Chapitre 2 G: Français - Néerlandais
        { id: 696, question: "Qu'est-ce que tu aimes faire?", answer: "Wat vind je leuk om te doen?" },
        { id: 697, question: "J'aime faire du sport.", answer: "Ik vind het leuk om te sporten." },
        { id: 698, question: "J'aime aller au cinéma.", answer: "Ik vind het leuk om naar de bioscoop te gaan." },
        { id: 699, question: "Pourquoi tu aimes ça?", answer: "Waarom vind je dat leuk?" },
        { id: 700, question: "Parce que j'aime être dehors.", answer: "Omdat ik graag buiten ben." },
        { id: 701, question: "Parce que c'est super.", answer: "Omdat het super is." },
        { id: 702, question: "Parce que je suis sportif.", answer: "Omdat ik sportief ben." },
        { id: 703, question: "Qu'est-ce que tu n'aimes pas faire?", answer: "Wat vind je niet leuk om te doen?" },
        { id: 704, question: "Je déteste ranger ma chambre.", answer: "Ik heb een hekel aan mijn kamer opruimen." },

        //// Chapitre 2 G: Néerlandais - Français
        //{ id: 705, question: "Wat vind je leuk om te doen?", answer: "Qu'est-ce que tu aimes faire?" },
        //{ id: 706, question: "Ik vind het leuk om te sporten.", answer: "J'aime faire du sport." },
        //{ id: 707, question: "Ik vind het leuk om naar de bioscoop te gaan.", answer: "J'aime aller au cinema." },
        //{ id: 708, question: "Waarom vind je dat leuk?", answer: "Pourquoi tu aimes ca?" },
        //{ id: 709, question: "Omdat ik graag buiten ben.", answer: "Parce que j'aime etre dehors." },
        //{ id: 710, question: "Omdat het super is.", answer: "Parce que c'est super." },
        //{ id: 711, question: "Omdat ik sportief ben.", answer: "Parce que je suis sportif." },
        //{ id: 712, question: "Wat vind je niet leuk om te doen?", answer: "Qu'est-ce que tu n'aimes pas faire?" },
        //{ id: 713, question: "Ik heb een hekel aan mijn kamer opruimen.", answer: "Je deteste ranger ma chambre." },

        // Chapitre 5
        //// A
        //{ id: 188, question: "être en forme", answer: "in vorm zijn" },
        //{ id: 189, question: "malade", answer: "ziek" },
        //{ id: 190, question: "grave", answer: "ernstig" },
        //{ id: 191, question: "dangereux, dangereuse", answer: "gevaarlijk" },
        //{ id: 192, question: "repose-toi bien", answer: "rust goed uit" },
        //{ id: 193, question: "fais attention", answer: "pas op" },
        //{ id: 194, question: "arrête", answer: "hou op" },
        //{ id: 195, question: "vas-y", answer: "ga je gang" },
        //{ id: 196, question: "viens", answer: "kom" },
        //{ id: 197, question: "c'est mieux", answer: "het is beter" },
        //{ id: 198, question: "rater", answer: "missen" },
        //{ id: 199, question: "avoir peur", answer: "bang zijn" },
        //{ id: 200, question: "essayer", answer: "proberen" },
        //{ id: 201, question: "bouger", answer: "bewegen" },
        //{ id: 202, question: "attendre", answer: "wachten" },
        //{ id: 203, question: "apprendre à", answer: "leren om" },
        //{ id: 204, question: "participer à", answer: "meedoen aan" },
        //{ id: 205, question: "facile", answer: "makkelijk" },
        //{ id: 206, question: "peut-être", answer: "misschien" },
        //{ id: 207, question: "sûr(e)", answer: "zeker" },

        //// A1
        //{ id: 250, question: "in vorm zijn", answer: "etre en forme" },
        //{ id: 251, question: "ziek", answer: "malade" },
        //{ id: 252, question: "ernstig", answer: "grave" },
        //{ id: 253, question: "gevaarlijk", answer: "dangereux" },
        //{ id: 254, question: "rust goed uit", answer: "repose-toi bien" },
        //{ id: 255, question: "pas op", answer: "fais attention" },
        //{ id: 256, question: "hou op", answer: "arrete" },
        //{ id: 257, question: "ga je gang", answer: "vas-y" },
        //{ id: 258, question: "kom", answer: "viens" },
        //{ id: 259, question: "het is beter", answer: "c est mieux" },
        //{ id: 260, question: "missen", answer: "rater" },
        //{ id: 261, question: "bang zijn", answer: "avoir peur" },
        //{ id: 262, question: "proberen", answer: "essayer" },
        //{ id: 263, question: "bewegen", answer: "bouger" },
        //{ id: 264, question: "wachten", answer: "attendre" },
        //{ id: 265, question: "leren om", answer: "apprendre a" },
        //{ id: 266, question: "meedoen aan", answer: "participer a" },
        //{ id: 267, question: "makkelijk", answer: "facile" },
        //{ id: 268, question: "misschien", answer: "peut-etre" },
        //{ id: 269, question: "zeker", answer: "sure" },

        //// B
        //{ id: 208, question: "l’hôpital (m)", answer: "het ziekenhuis" },
        //{ id: 209, question: "chez le docteur", answer: "bij de dokter" },
        //{ id: 210, question: "le médicament", answer: "het medicijn" },
        //{ id: 211, question: "guérir", answer: "genezen" },
        //{ id: 212, question: "traiter", answer: "behandelen" },
        //{ id: 213, question: "fatigué(e)", answer: "moe" },
        //{ id: 214, question: "utiliser", answer: "gebruiken" },
        //{ id: 215, question: "le conseil", answer: "het advies" },
        //{ id: 216, question: "partout", answer: "overal" },
        //{ id: 217, question: "contre", answer: "tegen" },
        //{ id: 218, question: "le corps", answer: "het lichaam" },
        //{ id: 219, question: "la gorge", answer: "de keel" },
        //{ id: 220, question: "le ventre", answer: "de buik" },
        //{ id: 221, question: "le dos", answer: "de rug" },
        //{ id: 222, question: "la main", answer: "de hand" },
        //{ id: 223, question: "la jambe", answer: "het been" },
        //{ id: 224, question: "le pied", answer: "de voet" },
        //{ id: 225, question: "le doigt", answer: "de vinger" },
        //{ id: 226, question: "l’oreille (v)", answer: "het oor" },
        //{ id: 227, question: "les yeux (m mv)", answer: "de ogen" },

        //// B1
        //{ id: 270, question: "het ziekenhuis", answer: "l hopital" },
        //{ id: 271, question: "bij de dokter", answer: "chez le docteur" },
        //{ id: 272, question: "het medicijn", answer: "le medicament" },
        //{ id: 273, question: "genezen", answer: "guerir" },
        //{ id: 274, question: "behandelen", answer: "traiter" },
        //{ id: 275, question: "moe", answer: "fatigue" },
        //{ id: 276, question: "gebruiken", answer: "utiliser" },
        //{ id: 277, question: "het advies", answer: "le conseil" },
        //{ id: 278, question: "overal", answer: "partout" },
        //{ id: 279, question: "tegen", answer: "contre" },
        //{ id: 280, question: "het lichaam", answer: "le corps" },
        //{ id: 281, question: "de keel", answer: "la gorge" },
        //{ id: 282, question: "de buik", answer: "le ventre" },
        //{ id: 283, question: "de rug", answer: "le dos" },
        //{ id: 284, question: "de hand", answer: "la main" },
        //{ id: 285, question: "het been", answer: "la jambe" },
        //{ id: 286, question: "de voet", answer: "le pied" },
        //{ id: 287, question: "de vinger", answer: "le doigt" },
        //{ id: 288, question: "het oor", answer: "l'oreille" },
        //{ id: 289, question: "de ogen", answer: "les yeux" },

        //// C
        //{ id: 228, question: "Ça va ?", answer: "Gaat het?" },
        //{ id: 229, question: "Non, je pense que je suis malade.", answer: "Nee ik denk dat ik ziek ben" },
        //{ id: 230, question: "Je ne me sens pas bien.", answer: "Ik voel me niet goed" },
        //{ id: 231, question: "Qu’est-ce que tu as ?", answer: "Wat heb je?" },
        //{ id: 232, question: "J’ai mal à la tête.", answer: "Ik heb hoofdpijn" },
        //{ id: 233, question: "J’ai 39 de fièvre.", answer: "Ik heb 39 graden koorts" },
        //{ id: 234, question: "J’ai eu un accident.", answer: "Ik heb een ongeluk gehad" },
        //{ id: 235, question: "J’ai le bras cassé.", answer: "Ik heb een gebroken arm" },
        //{ id: 236, question: "Tu vas voir le docteur ?", answer: "Ga je naar de dokter?" },
        //{ id: 237, question: "Oui, j'ai rendez-vous cet après-midi.", answer: "Ja ik heb vanmiddag een afspraak" },
        //{ id: 238, question: "Non, je reste au lit.", answer: "Nee ik blijf in bed" },

        //// C1
        //{ id: 290, question: "Gaat het?", answer: "Ca va?" },
        //{ id: 291, question: "Nee, ik denk dat ik ziek ben.", answer: "Non je pense que je suis malade" },
        //{ id: 292, question: "Ik voel me niet goed.", answer: "Je ne me sens pas bien" },
        //{ id: 293, question: "Wat heb je?", answer: "Qu est-ce que tu as?" },
        //{ id: 294, question: "Ik heb hoofdpijn.", answer: "J ai mal a la tete" },
        //{ id: 295, question: "Ik heb 39 graden koorts.", answer: "J ai 39 de fievre" },
        //{ id: 296, question: "Ik heb een ongeluk gehad.", answer: "J ai eu un accident" },
        //{ id: 297, question: "Ik heb een gebroken arm.", answer: "J ai le bras casse" },
        //{ id: 298, question: "Ga je naar de dokter?", answer: "Tu vas voir le docteur?" },
        //{ id: 299, question: "Ja, ik heb vanmiddag een afspraak.", answer: "Oui j ai rendez-vous cet apres-midi" },
        //{ id: 300, question: "Nee, ik blijf in bed.", answer: "Non je reste au lit" },

        //// G
        //{ id: 239, question: "Tu es en bonne santé ?", answer: "Ben je gezond?" },
        //{ id: 240, question: "Oui, je ne suis jamais malade.", answer: "Ja, ik ben nooit ziek." },
        //{ id: 241, question: "Tu fais du sport ?", answer: "Doe jij aan sport?" },
        //{ id: 242, question: "Oui, parce que j'aime bouger.", answer: "Ja, omdat ik het leuk vind om te bewegen." },
        //{ id: 243, question: "Non, je ne fais pas de sport.", answer: "Nee, ik doe niet aan sport." },
        //{ id: 244, question: "Qu’est-ce que tu fais comme sport ?", answer: "Wat doe je voor sport?" },
        //{ id: 245, question: "Je fais du foot.", answer: "Ik voetbal." },
        //{ id: 246, question: "Je m’entraîne trois fois par semaine.", answer: "Ik train drie keer per week." },
        //{ id: 247, question: "Est-ce que tu manges bien ?", answer: "Eet je goed?" },
        //{ id: 248, question: "Oui, je mange beaucoup de fruits.", answer: "Ja, ik eet veel fruit." },
        //{ id: 249, question: "Mais je déteste les légumes.", answer: "Maar ik lust geen groenten." },

        //// G1
        //{ id: 301, question: "Ben je gezond?", answer: "Tu es en bonne sante?" },
        //{ id: 302, question: "Ja, ik ben nooit ziek.", answer: "Oui, je ne suis jamais malade." },
        //{ id: 303, question: "Doe jij aan sport?", answer: "Tu fais du sport?" },
        //{ id: 304, question: "Ja, omdat ik het leuk vind om te bewegen.", answer: "Oui, parce que j'aime bouger." },
        //{ id: 305, question: "Nee, ik doe niet aan sport.", answer: "Non, je ne fais pas de sport." },
        //{ id: 306, question: "Wat doe je voor sport?", answer: "Qu'est-ce que tu fais comme sport?" },
        //{ id: 307, question: "Ik voetbal.", answer: "Je fais du foot." },
        //{ id: 308, question: "Ik train drie keer per week.", answer: "Je m'entraine trois fois par semaine." },
        //{ id: 309, question: "Eet je goed?", answer: "Est-ce que tu manges bien?" },
        //{ id: 310, question: "Ja, ik eet veel fruit.", answer: "Oui, je mange beaucoup de fruits." },
        //{ id: 311, question: "Maar ik lust geen groenten.", answer: "Mais je deteste les legumes." },
        



        // hieronder is oud 
        
        // Chapitre 1
        // A
        //{ id: 1, question: "la rentrée", answer: "de eerste schooldag" },
        //{ id: 2, question: "rencontrer", answer: "ontmoeten" },
        //{ id: 3, question: "l'amie", answer: "de vriend" },
        //{ id: 4, question: "le frère", answer: "de broer" },
        //{ id: 5, question: "le/la jeune", answer: "de jongere" },
        //{ id: 6, question: "la découverte", answer: "de ontdekking" },
        //{ id: 7, question: "en avion", answer: "met het vliegtuig" },
        //{ id: 8, question: "en train", answer: "met de trein" },
        //{ id: 9, question: "en bateau", answer: "met de boot" },
        //{ id: 10, question: "en voiture", answer: "met de auto" },
        //{ id: 11, question: "pourqoi", answer: "waarom" },
        //{ id: 12, question: "parce que", answer: "omdat" },
        //{ id: 13, question: "mais", answer: "maar" },
        //{ id: 14, question: "incroyable", answer: "ongelofelijk" },
        //{ id: 15, question: "contente", answer: "tevreden" },
        //{ id: 16, question: "en Espagne", answer: "in Spanje" },
        //{ id: 17, question: "en Allemagne", answer: "in Duitsland" },
        //{ id: 18, question: "en Angleterre", answer: "in Engeland" },
        //{ id: 19, question: "aux Pays-Bas", answer: "in Nederland" },
        //{ id: 20, question: "en Belgique", answer: "in België" },
        //// B
        //{ id: 21, question: "le voyage", answer: "de reis" },
        //{ id: 22, question: "le pays", answer: "het land" },
        //{ id: 23, question: "la famille", answer: "de familie" },
        //{ id: 24, question: "le soeur", answer: "de zus" },
        //{ id: 25, question: "le/la jeune", answer: "de jongere" },
        //{ id: 26, question: "la découverte", answer: "de ontdekking" },
        //{ id: 27, question: "en avion", answer: "met het vliegtuig" },
        //{ id: 28, question: "en train", answer: "met de trein" },
        //{ id: 29, question: "en bateau", answer: "met de boot" },
        //{ id: 30, question: "en voiture", answer: "met de auto" },
        //{ id: 31, question: "pourqoi", answer: "waarom" },
        //{ id: 32, question: "parce que", answer: "omdat" },
        //{ id: 33, question: "mais", answer: "maar" },
        //{ id: 34, question: "incroyable", answer: "ongelofelijk" },
        //{ id: 35, question: "contente", answer: "tevreden" },
        //{ id: 36, question: "en Espagne", answer: "in Spanje" },
        //{ id: 37, question: "en Allemagne", answer: "in Duitsland" },
        //{ id: 38, question: "en Angleterre", answer: "in Engeland" },
        //{ id: 39, question: "aux Pays-Bas", answer: "in Nederland" },
        //{ id: 40, question: "en Belgique", answer: "in België" },

        // Chapitre 2
        //// A
        //{ id: 41, question: "le mariage", answer: "het huwelijk" },
        //{ id: 42, question: "la fête", answer: "het feest" },
        //{ id: 43, question: "le cousin, la cousine", answer: "de neef, de nicht" },
        //{ id: 44, question: "tout le monde", answer: "iedereen" },
        //{ id: 45, question: "j'attends", answer: "ik wacht op" },
        //{ id: 46, question: "un/une autre", answer: "een ander" },
        //{ id: 47, question: "là-bas", answer: "daarginds" },
        //{ id: 48, question: "à coté de", answer: "naast" },
        //{ id: 49, question: "souvent", answer: "vaak" },
        //{ id: 50, question: "parfois", answer: "soms" },
        //{ id: 51, question: "mignon(ne)", answer: "schattig" },
        //{ id: 52, question: "pénible", answer: "lastig" },
        //{ id: 53, question: "sympa", answer: "aardig" },
        //{ id: 54, question: "le/la pauvre", answer: "de arme ziel" },
        //{ id: 55, question: "en train de", answer: "bezig met" },
        //{ id: 56, question: "on vient", answer: "we komen" },
        //{ id: 57, question: "je n'ai pas faim", answer: "ik heb geen honger" },
        //{ id: 58, question: "regarder", answer: "kijken" },
        //{ id: 59, question: "partager", answer: "delen" },
        //{ id: 60, question: "changer", answer: "veranderen" },

        //// B
        //{ id: 61, question: "le lapin", answer: "het konijn" },
        //{ id: 62, question: "la tortue", answer: "de schildpad" },
        //{ id: 63, question: "le hamster", answer: "de hamster" },
        //{ id: 64, question: "l'oiseau m", answer: "de vogel" },
        //{ id: 65, question: "le poisson", answer: "de vis" },
        //{ id: 66, question: "le cochon d'Inde", answer: "de cavia" },
        //{ id: 67, question: "je m'occupe de", answer: "ik zorg voor" },
        //{ id: 68, question: "la nourriture", answer: "het voedsel" },
        //{ id: 69, question: "malade", answer: "ziek" },
        //{ id: 70, question: "heureux, heureuse", answer: "gelukkig" },
        //{ id: 71, question: "vieux, vieille", answer: "oud" },
        //{ id: 72, question: "actif, active", answer: "actief" },
        //{ id: 73, question: "gentil(le)", answer: "aardig" },
        //{ id: 74, question: "câlin(e)", answer: "aanhalig" },
        //{ id: 75, question: "intelligent(e)", answer: "slim" },
        //{ id: 76, question: "acheter", answer: "kopen" },
        //{ id: 77, question: "donner", answer: "geven" },
        //{ id: 78, question: "exister", answer: "bestaan" },
        //{ id: 79, question: "aider", answer: "helpen" },
        //{ id: 80, question: "on peut", answer: "we kunnen" },

        //// C (sentences)
        //{ id: 81, question: "Heb je broers en zussen?", answer: "Tu as des freres et soeurs?" },
        //{ id: 82, question: "Ja, ik heb een zusje van tien.", answer: "Oui, j’ai une petite soeur de dix ans." },
        //{ id: 83, question: "Hoe heet zij?", answer: "Comment elle s’appelle?" },
        //{ id: 84, question: "Zij heet Samira.", answer: "Elle s’appelle Samira." },
        //{ id: 85, question: "Hoe is zij?", answer: "Elle est comment?" },
        //{ id: 86, question: "Ze is schattig. Maar soms is ze lastig.", answer: "Elle est adorable. Mais, parfois elle est penible." },
        //{ id: 87, question: "Wat doen jullie graag samen?", answer: "Qu'est-ce que vous aimez faire ensemble?" },
        //{ id: 88, question: "We kijken graag tv.", answer: "On aime regarder la tele." },
        //{ id: 89, question: "Heb jij een huisdier?", answer: "Tu as un animal domestique?" },
        //{ id: 90, question: "Ja, ik heb een hond en twee katten.", answer: "Oui, j’ai un chien et deux chats." },
        //{ id: 91, question: "Mijn hond heet Brownie en hij is erg oud.", answer: "Mon chien s’appelle Brownie et il est tres vieux." },

        //// E
        //{ id: 92, question: "la tante", answer: "de tante" },
        //{ id: 93, question: "le copain, la copine", answer: "de vriend, vriendin" },
        //{ id: 94, question: "le rendez-vous", answer: "de afspraak" },
        //{ id: 95, question: "le portable", answer: "de mobiele telefoon" },
        //{ id: 96, question: "la glace", answer: "het ijsje" },
        //{ id: 97, question: "content(e)", answer: "tevreden" },
        //{ id: 98, question: "interdit(e)", answer: "verboden" },
        //{ id: 99, question: "nul(le)", answer: "waardeloos" },
        //{ id: 100, question: "donc", answer: "dus" },
        //{ id: 101, question: "maintenant", answer: "nu" },
        //{ id: 102, question: "vite", answer: "snel" },
        //{ id: 103, question: "peut-être", answer: "misschien" },
        //{ id: 104, question: "après", answer: "daarna" },
        //{ id: 105, question: "arrêter", answer: "ophouden" },
        //{ id: 106, question: "j'en ai marre", answer: "ik ben het zat" },
        //{ id: 107, question: "présenter", answer: "voorstellen" },
        //{ id: 108, question: "écouter", answer: "luisteren" },
        //{ id: 109, question: "participer à", answer: "meedoen aan" },
        //{ id: 110, question: "trouver", answer: "vinden" },
        //{ id: 111, question: "gagner", answer: "winnen" },

        //// F
        //{ id: 112, question: "la maison", answer: "het huis" },
        //{ id: 113, question: "la cuisine", answer: "de keuken" },
        //{ id: 114, question: "la chambre", answer: "de kamer" },
        //{ id: 115, question: "le salon", answer: "de woonkamer" },
        //{ id: 116, question: "la salle de bains", answer: "de badkamer" },
        //{ id: 117, question: "le lit", answer: "het bed" },
        //{ id: 118, question: "l'armoire v", answer: "de kast" },
        //{ id: 119, question: "la table", answer: "de tafel" },
        //{ id: 120, question: "la chaise", answer: "de stoel" },
        //{ id: 121, question: "la fenêtre", answer: "het raam" },
        //{ id: 122, question: "les loisirs m mv", answer: "de vrije tijd" },
        //{ id: 123, question: "le paysage", answer: "het landschap" },
        //{ id: 124, question: "car", answer: "want" },
        //{ id: 125, question: "je me lève", answer: "ik sta op" },
        //{ id: 126, question: "tôt", answer: "vroeg" },
        //{ id: 127, question: "dormir", answer: "slapen" },
        //{ id: 128, question: "travailler", answer: "werken" },
        //{ id: 129, question: "jouer à la console", answer: "gamen" },
        //{ id: 130, question: "vivre", answer: "leven" },
        //{ id: 131, question: "je vis", answer: "ik leef" },

        //// G (sentences)
        //{ id: 132, question: "Waar woon jij?", answer: "Tu habites ou?" },
        //{ id: 133, question: "Ik woon in Parijs.", answer: "J’habite a Paris." },
        //{ id: 134, question: "Woon jij in een huis?", answer: "Tu habites dans une maison?" },
        //{ id: 135, question: "Nee, ik woon in een flat.", answer: "Non, j’habite dans un appartement." },
        //{ id: 136, question: "Hoe vind jij jouw slaapkamer?", answer: "Comment tu trouves ta chambre?" },
        //{ id: 137, question: "Ik vind mijn slaapkamer leuk, hij is groot.", answer: "J’aime bien ma chambre, elle est grande." },
        //{ id: 138, question: "Er staat een bed in en een bureau.", answer: "Il y a un lit et un bureau." },
        //{ id: 139, question: "Ben jij vaak in jouw slaapkamer?", answer: "Tu es souvent dans ta chambre?" },
        //{ id: 140, question: "Ja, om te kletsen met mijn vrienden.", answer: "Oui, pour discuter avec mes amis." },
        //{ id: 141, question: "Wat doe je in je kamer?", answer: "Qu’est-ce que tu fais dans ta chambre?" },
        //{ id: 142, question: "Ik maak huiswerk en ik luister naar muziek.", answer: "Je fais mes devoirs et j’ecoute de la musique." },

        // Chapitre 8

        //// A
        //{ id: 1, question: "le pantalon", answer: "de broek" },
        //{ id: 2, question: "la jupe", answer: "de rok" },
        //{ id: 3, question: "la robe", answer: "de jurk" },
        //{ id: 4, question: "le pull", answer: "de trui" },
        //{ id: 5, question: "les chaussures", answer: "de schoenen" },
        //{ id: 6, question: "la taille", answer: "de kledingmaat" },
        //{ id: 7, question: "essayer", answer: "passen" },
        //{ id: 8, question: "le marché", answer: "de markt" },
        //{ id: 9, question: "le vêtement", answer: "het kledingstuk" },
        //{ id: 10, question: "hésiter", answer: "twijfelen" },
        //{ id: 11, question: "un peu", answer: "een beetje" },
        //{ id: 12, question: "vraiment", answer: "echt" },
        //{ id: 13, question: "moche", answer: "lelijk" },
        //{ id: 14, question: "branché(e)", answer: "in de mode" },
        //{ id: 15, question: "sportif, sportive", answer: "sportief" },
        //{ id: 16, question: "l'anniversaire", answer: "de verjaardag" },
        //{ id: 17, question: "d'abord", answer: "eerst" },
        //{ id: 18, question: "ensuite", answer: "daarna" },
        //{ id: 19, question: "prendre rendez-vous", answer: "afspreken" },
        //{ id: 20, question: "viens!", answer: "kom!" },

        //// A1
        //{ id: 53, question: "de broek", answer: "le pantalon" },
        //{ id: 54, question: "de rok", answer: "la jupe" },
        //{ id: 55, question: "de jurk", answer: "la robe" },
        //{ id: 56, question: "de trui", answer: "le pull" },
        //{ id: 57, question: "de schoenen", answer: "les chaussures" },
        //{ id: 58, question: "de kledingmaat", answer: "la taille" },
        //{ id: 59, question: "passen", answer: "essayer" },
        //{ id: 60, question: "de markt", answer: "le marche" },
        //{ id: 61, question: "het kledingstuk", answer: "le vetement" },
        //{ id: 62, question: "twijfelen", answer: "hesiter" },
        //{ id: 63, question: "een beetje", answer: "un peu" },
        //{ id: 64, question: "echt", answer: "vraiment" },
        //{ id: 65, question: "lelijk", answer: "moche" },
        //{ id: 66, question: "in de mode", answer: "branche(e)" },
        //{ id: 67, question: "sportief", answer: "sportif" },
        //{ id: 68, question: "de verjaardag", answer: "l anniversaire" },
        //{ id: 69, question: "eerst", answer: "d abord" },
        //{ id: 70, question: "daarna", answer: "ensuite" },
        //{ id: 71, question: "afspreken", answer: "prendre rendez-vous" },
        //{ id: 72, question: "kom!", answer: "viens!" },

        //// B
        //{ id: 21, question: "le sac", answer: "de tas" },
        //{ id: 22, question: "le T-shirt", answer: "het T-shirt" },
        //{ id: 23, question: "les lunettes de soleil", answer: "de zonnebril" },
        //{ id: 24, question: "les baskets", answer: "de sportschoenen" },
        //{ id: 25, question: "les bottes", answer: "de laarzen" },
        //{ id: 26, question: "faire du shopping", answer: "shoppen, winkelen" },
        //{ id: 27, question: "avoir besoin de", answer: "nodig hebben" },
        //{ id: 28, question: "l'argent (de poche)", answer: "het zakgeld" },
        //{ id: 29, question: "dépenser", answer: "uitgeven" },
        //{ id: 30, question: "le magasin", answer: "de winkel" },
        //{ id: 31, question: "la chose", answer: "het ding" },
        //{ id: 32, question: "utile", answer: "nuttig" },
        //{ id: 33, question: "rigolo, rigolotte", answer: "lollig" },
        //{ id: 34, question: "drôle", answer: "grappig" },
        //{ id: 35, question: "nécessaire", answer: "noodzakelijk" },
        //{ id: 36, question: "souvent", answer: "vaak" },
        //{ id: 37, question: "assez", answer: "nogal, genoeg" },
        //{ id: 38, question: "tout de suite", answer: "direct" },
        //{ id: 39, question: "la semaine", answer: "de week" },
        //{ id: 40, question: "mettre", answer: "aantrekken" },

        //// B1
        //{ id: 73, question: "de tas", answer: "le sac" },
        //{ id: 74, question: "het T-shirt", answer: "le T-shirt" },
        //{ id: 75, question: "de zonnebril", answer: "les lunettes de soleil" },
        //{ id: 76, question: "de sportschoenen", answer: "les baskets" },
        //{ id: 77, question: "de laarzen", answer: "les bottes" },
        //{ id: 78, question: "shoppen, winkelen", answer: "faire du shopping" },
        //{ id: 79, question: "nodig hebben", answer: "avoir besoin de" },
        //{ id: 80, question: "het zakgeld", answer: "l argent (de poche)" },
        //{ id: 81, question: "uitgeven", answer: "depenser" },
        //{ id: 82, question: "de winkel", answer: "le magasin" },
        //{ id: 83, question: "het ding", answer: "la chose" },
        //{ id: 84, question: "nuttig", answer: "utile" },
        //{ id: 85, question: "lollig", answer: "rigolo" },
        //{ id: 86, question: "grappig", answer: "drole" },
        //{ id: 87, question: "noodzakelijk", answer: "necessaire" },
        //{ id: 88, question: "vaak", answer: "souvent" },
        //{ id: 89, question: "nogal, genoeg", answer: "assez" },
        //{ id: 90, question: "direct", answer: "tout de suite" },
        //{ id: 91, question: "de week", answer: "la semaine" },
        //{ id: 92, question: "aantrekken", answer: "mettre" },

        //// C
        //{ id: 41, question: "On va dans ce magasin?", answer: "Gaan we deze winkel in?" },
        //{ id: 42, question: "Bonne idée! Tu veux acheter quelque chose?", answer: "Goed idee! Wil je iets kopen?" },
        //{ id: 43, question: "Oui, je voudrais acheter un nouveau jean.", answer: "Ja, ik wil graag een nieuwe spijkerbroek kopen" },
        //{ id: 44, question: "Comment tu trouves ce jean bleu?", answer: "Hoe vind je deze blauwe spijkerbroek?" },
        //{ id: 45, question: "Il est pas mal. Il coute combien?", answer: "Hij is niet slecht. Wat kost hij?" },
        //{ id: 46, question: "Il coute trente euros (seulement).", answer: "Hij kost maar dertig euro" },
        //{ id: 47, question: "Ce n'est pas cher.", answer: "Dat is niet duur" },
        //{ id: 48, question: "Je vais l'essayer.", answer: "Ik ga hem passen" },
        //{ id: 49, question: "Tu fais quelle taille?", answer: "Welke maat heb je?" },
        //{ id: 50, question: "Je fais du S ou du M.", answer: "Ik heb S of M" },
        //{ id: 51, question: "Voilà, un M.", answer: "Hier is een M" },
        //{ id: 52, question: "Dommage, il est trop grand.", answer: "Jammer, hij is te groot" },


        //// C1
        //{ id: 93, question: "Gaan we deze winkel in?", answer: "On va dans ce magasin?" },
        //{ id: 94, question: "Goed idee! Wil je iets kopen?", answer: "Bonne idee! Tu veux acheter quelque chose?" },
        //{ id: 95, question: "Ja, ik wil graag een nieuwe spijkerbroek kopen.", answer: "Oui, je voudrais acheter un nouveau jean." },
        //{ id: 96, question: "Hoe vind je deze blauwe spijkerbroek?", answer: "Comment tu trouves ce jean bleu?" },
        //{ id: 97, question: "Hij is niet slecht. Wat kost hij?", answer: "Il est pas mal. Il coute combien?" },
        //{ id: 98, question: "Hij kost (maar) dertig euro.", answer: "Il coute trente euros (seulement)." },
        //{ id: 99, question: "Dat is niet duur.", answer: "Ce n'est pas cher." },
        //{ id: 100, question: "Ik ga hem passen.", answer: "Je vais l'essayer." },
        //{ id: 101, question: "Welke maat heb je?", answer: "Tu fais quelle taille?" },
        //{ id: 102, question: "Ik heb S of M.", answer: "Je fais du S ou du M." },
        //{ id: 103, question: "Hier is een M.", answer: "Voila, un M." },
        //{ id: 104, question: "Jammer, hij is te groot.", answer: "Dommage, il est trop grand." },        
        
        //{ id: 1, question: "le frère", answer: "de broer" },
        //{ id: 2, question: "la sœur", answer: "de zus" },
        //{ id: 3, question: "le cousin", answer: "de neef" },
        //{ id: 4, question: "la cousine", answer: "de nicht" },
        //{ id: 5, question: "le grand-père", answer: "de opa" },
        //{ id: 6, question: "la grand-mère", answer: "de oma" },
        //{ id: 7, question: "drôle", answer: "grappig" },
        //{ id: 8, question: "chouette", answer: "leuk" },
        //{ id: 9, question: "bien", answer: "goed" },
        //{ id: 10, question: "pas mal", answer: "niet slecht" },
        //{ id: 11, question: "l'ami", answer: "de vriend" },
        //{ id: 12, question: "l'amie", answer: "de vriendin" },
        //{ id: 13, question: "le weekend", answer: "het weekend" },
        //{ id: 14, question: "hier", answer: "gisteren" },
        //{ id: 15, question: "la semaine", answer: "de week" },
        //{ id: 16, question: "dernier", answer: "vorige" },
        //{ id: 17, question: "prochaine", answer: "volgende" },
        //{ id: 18, question: "jouer", answer: "spelen" },
        //{ id: 19, question: "le but", answer: "het doelpunt" },
        //{ id: 20, question: "l'équipe", answer: "het team" },
        //{ id: 21, question: "perdu", answer: "verloren" },
        //{ id: 22, question: "gagné", answer: "gewonnen" },

        //// 5B
        //{ id: 23, question: "janvier", answer: "januari" },
        //{ id: 24, question: "février", answer: "februari" },
        //{ id: 25, question: "mars", answer: "maart" },
        //{ id: 26, question: "avril", answer: "april" },
        //{ id: 27, question: "mai", answer: "mei" },
        //{ id: 28, question: "juin", answer: "juni" },
        //{ id: 29, question: "juillet", answer: "juli" },
        //{ id: 30, question: "aout", answer: "augustus" },
        //{ id: 31, question: "septembre", answer: "september" },
        //{ id: 32, question: "octobre", answer: "oktober" },
        //{ id: 33, question: "novembre", answer: "november" },
        //{ id: 34, question: "décembre", answer: "december" },
        //{ id: 35, question: "lundi", answer: "maandag" },
        //{ id: 36, question: "mardi", answer: "dinsdag" },
        //{ id: 37, question: "mercredi", answer: "woensdag" },
        //{ id: 38, question: "jeudi", answer: "donderdag" },
        //{ id: 39, question: "vendredi", answer: "vrijdag" },
        //{ id: 40, question: "samedi", answer: "zaterdag" },
        //{ id: 41, question: "dimanche", answer: "zondag" },
        //{ id: 42, question: "le soir", answer: "'s avonds" },
        //{ id: 43, question: "l'apres-midi", answer: "'s middags" },
        //{ id: 44, question: "le jour", answer: "de dag" },
        //{ id: 45, question: "l'anniversaire", answer: "de verjaardag" },
        //{ id: 46, question: "fêter", answer: "vieren" },
        //{ id: 47, question: "la chose", answer: "het ding" },
        //{id: 48, question: "demander", answer: "vragen" },
        //{id: 49, question: "le repas", answer: "de maaltijd" },
        //{id: 50, question: "l'endroit", answer: "de plaats" },
        //{id: 51, question: "créatif", answer: "creatief" },
        //{id: 52, question: "sociable", answer: "sociaal" },
        //{id: 53, question: "enthousiaste", answer: "enthousiast" },

        ////5C
        //id: 54, question: "Tu as passé un bon weekend?", answer: "Heb je een goed weekend gehad?"},
        //{id: 55, question: "Oui, j'ai fêté mon anniversaire", answer: "Ja, ik heb mijn verjaardag gevierd"},
        //{id: 56, question: "Oui, on a regardé un film", answer: "Ja, wij hebben een film gekeken"},
        //{ id: 57, question: "Avec qui?", answer: "Met wie?" },
        //{id: 58, question: "Avec mes copains et Enzo", answer: "Met mijn vrienden en Enzo",},
        //{ id: 59, question: "C'est qui, Enzo?", answer: "Wie is dat, Enzo?" },
        //{ id: 60, question: "C'est mon cousin", answer: "Dat is mijn neef" },
        //{ id: 61, question: "C'était bein?", answer: "Was het leuk?" },
        //{ id: 62, question: "Oui, c'était génial", answer: "Ja, het was super" },
        //{id: 63, question: "C'est quand ton anniversaire?", answer: "Wanneer ben je jarig?" },
        //{ id: 64, question: "C'est la quatre avril", answer: "Op 4 april" },

        //// 5E
        //{ id: 65, question: "les lunettes", answer: "de bril" },
        //{ id: 66, question: "les cheveux", answer: "het haar" },
        //{ id: 67, question: "les yeux", answer: "de ogen" },
        //{ id: 68, question: "de taille moyenne", answer: "van gemiddelde lengte" },
        //{ id: 69, question: "porter", answer: "dragen" },
        //{ id: 70, question: "il mesure 1m75", answer: "hij is 1.75m lang" },
        //{ id: 71, question: "gros/grosse", answer: "dik" },
        //{ id: 72, question: "cher/chère", answer: "duur, lieve" },
        //{ id: 73, question: "donc", answer: "dus" },
        //{ id: 74, question: "peut-être", answer: "misschien" },
        //{ id: 75, question: "blanc/blanche", answer: "wit" },
        //{ id: 76, question: "noir(e)", answer: "zwart" },
        //{ id: 77, question: "bleu(e)", answer: "blauw" },
        //{ id: 78, question: "rouge", answer: "rood" },
        //{ id: 79, question: "jaune", answer: "geel" },
        //{ id: 80, question: "vert(e)", answer: "groen" },
        //{ id: 81, question: "gris(e)", answer: "grijs" },
        //{ id: 82, question: "marron", answer: "bruin ogen" },
        //{ id: 83, question: "brun(e)", answer: "bruin haar" },
        //{ id: 84, question: "roux/rousse", answer: "rossig haar" },
        //{ id: 85, question: "blond(e)", answer: "blond" },
        //{ id: 86, question: "rose", answer: "roze" },

        //// 6F (van boek 1?)
        //{ id: 168, question: "le village", answer: "het dorp" },
        //{ id: 169, question: "la vile", answer: "de stad" },
        //{ id: 170, question: "la campange", answer: "het platteland" },
        //{ id: 171, question: "l'immeuble", answer: "het flatgebouw" },
        //{ id: 172, question: "l'appartement", answer: "het appartement" },
        //{ id: 173, question: "chez moi", answer: "bij mij thuis" },
        //{ id: 174, question: "la maison", answer: "het huis" },
        //{ id: 175, question: "le jardin", answer: "de tuin" },
        //{ id: 176, question: "le chien", answer: "de hond" },
        //{ id: 177, question: "le chat", answer: "de kat" },
        //{ id: 178, question: "il faut", answer: "je moet" },
        //{ id: 179, question: "prendre", answer: "nemen" },
        //{ id: 180, question: "autre", answer: "andere" },
        //{ id: 181, question: "plus de", answer: "meer dan" },
        //{ id: 182, question: "la chose", answer: "het ding" },
        //{ id: 183, question: "trop de monde", answer: "te veel mensen" },
        //{ id: 184, question: "à côte de", answer: "dichtbij" },
        //{ id: 185, question: "le parc", answer: "het park" },
        //{ id: 186, question: "le/la jeune", answer: "de jongere" },
        //{ id: 187, question: "assez", answer: "genoeg" },
        //// A: Frans - Nederlands
        //{ id: 188, question: "le mariage", answer: "het huwelijk" },
        //{ id: 189, question: "la fête", answer: "het feest" },
        //{ id: 190, question: "le cousin, la cousine", answer: "de neef, de nicht" },
        //{ id: 191, question: "tout le monde", answer: "iedereen" },
        //{ id: 192, question: "j'attends", answer: "ik wacht" },
        //{ id: 193, question: "un/une autre", answer: "een ander" },
        //{ id: 194, question: "là-bas", answer: "daar" },
        //{ id: 195, question: "à coté de", answer: "naast" },
        //{ id: 196, question: "souvent", answer: "vaak" },
        //{ id: 197, question: "parfois", answer: "soms" },
        //{ id: 198, question: "mignon(ne)", answer: "schattig" },
        //{ id: 199, question: "pénible", answer: "lastig" },
        //{ id: 200, question: "sympa", answer: "aardig, leuk" },
        //{ id: 201, question: "le/la pauvre", answer: "de arme ziel" },
        //{ id: 202, question: "en train de", answer: "bezig met" },
        //{ id: 203, question: "on vient", answer: "we komen" },
        //{ id: 204, question: "je n'ai pas faim", answer: "ik heb geen honger" },
        //{ id: 205, question: "regarder", answer: "kijken" },
        //{ id: 206, question: "partager", answer: "delen" },
        //{ id: 207, question: "changer", answer: "veranderen" },

        //// A: Nederlands - Frans
        //{ id: 208, question: "het huwelijk", answer: "le mariage" },
        //{ id: 209, question: "het feest", answer: "la fête" },
        //{ id: 210, question: "de neef, de nicht", answer: "le cousin, la cousine" },
        //{ id: 211, question: "iedereen", answer: "tout le monde" },
        //{ id: 212, question: "ik wacht (op)", answer: "j'attends" },
        //{ id: 213, question: "een ander(e)", answer: "un/une autre" },
        //{ id: 214, question: "daar(ginds)", answer: "là-bas" },
        //{ id: 215, question: "naast", answer: "à coté de" },
        //{ id: 216, question: "vaak", answer: "souvent" },
        //{ id: 217, question: "soms", answer: "parfois" },
        //{ id: 218, question: "schattig", answer: "mignon(ne)" },
        //{ id: 219, question: "lastig", answer: "pénible" },
        //{ id: 220, question: "aardig, leuk", answer: "sympa" },
        //{ id: 221, question: "de arme ziel", answer: "le/la pauvre" },
        //{ id: 222, question: "bezig met", answer: "en train de" },
        //{ id: 223, question: "we komen", answer: "on vient" },
        //{ id: 224, question: "ik heb geen honger", answer: "je n'ai pas faim" },
        //{ id: 225, question: "kijken (naar)", answer: "regarder" },
        //{ id: 226, question: "delen", answer: "partager" },
        //{ id: 227, question: "veranderen", answer: "changer" },

        //// B: Frans - Nederlands
        //{ id: 228, question: "le lapin", answer: "het konijn" },
        //{ id: 229, question: "la tortue", answer: "de schildpad" },
        //{ id: 230, question: "le hamster", answer: "de hamster" },
        //{ id: 231, question: "l'oiseau m", answer: "de vogel" },
        //{ id: 232, question: "le poisson", answer: "de vis" },
        //{ id: 233, question: "le cochon d'Inde", answer: "de cavia" },
        //{ id: 234, question: "je m'occupe de", answer: "ik zorg voor" },
        //{ id: 235, question: "la nourriture", answer: "het voedsel, het eten" },
        //{ id: 236, question: "malade", answer: "ziek" },
        //{ id: 237, question: "heureux, heureuse", answer: "gelukkig" },
        //{ id: 238, question: "vieux, vieille", answer: "oud" },
        //{ id: 239, question: "actif, active", answer: "actief" },
        //{ id: 240, question: "gentil(le)", answer: "aardig, lief" },
        //{ id: 241, question: "câlin(e)", answer: "aanhalig" },
        //{ id: 242, question: "intelligent(e)", answer: "slim" },
        //{ id: 243, question: "acheter", answer: "kopen" },
        //{ id: 244, question: "donner", answer: "geven" },
        //{ id: 245, question: "exister", answer: "bestaan" },
        //{ id: 246, question: "aider", answer: "helpen" },
        //{ id: 247, question: "on peut", answer: "we kunnen" },

        //// B: Nederlands - Frans
        //{ id: 248, question: "het konijn", answer: "le lapin" },
        //{ id: 249, question: "de schildpad", answer: "la tortue" },
        //{ id: 250, question: "de hamster", answer: "le hamster" },
        //{ id: 251, question: "de vogel", answer: "l'oiseau m" },
        //{ id: 252, question: "de vis", answer: "le poisson" },
        //{ id: 253, question: "de cavia", answer: "le cochon d'Inde" },
        //{ id: 254, question: "ik zorg voor", answer: "je m'occupe de" },
        //{ id: 255, question: "het voedsel, het eten", answer: "la nourriture" },
        //{ id: 256, question: "ziek", answer: "malade" },
        //{ id: 257, question: "gelukkig", answer: "heureux, heureuse" },
        //{ id: 258, question: "oud", answer: "vieux, vieille" },
        //{ id: 259, question: "actief", answer: "actif, active" },
        //{ id: 260, question: "aardig, lief", answer: "gentil(le)" },
        //{ id: 261, question: "aanhalig", answer: "câlin(e)" },
        //{ id: 262, question: "slim", answer: "intelligent(e)" },
        //{ id: 263, question: "kopen", answer: "acheter" },
        //{ id: 264, question: "geven", answer: "donner" },
        //{ id: 265, question: "bestaan", answer: "exister" },
        //{ id: 266, question: "helpen", answer: "aider" },
        //{ id: 267, question: "we kunnen", answer: "on peut" },

        //// C: Frans - Nederlands
        //{ id: 268, question: "Tu as des frères et sœurs?", answer: "Heb je broers en zussen?" },
        //{ id: 269, question: "Oui, j'ai une petite sœur de dix ans.", answer: "Ja, ik heb een zusje van tien." },
        //{ id: 270, question: "Comment elle s'appelle?", answer: "Hoe heet zij?" },
        //{ id: 271, question: "Elle s'appelle Samira.", answer: "Zij heet Samira." },
        //{ id: 272, question: "Elle est comment?", answer: "Hoe heet zij?" },
        //{ id: 273, question: "Elle est adorable. Mais, parfois elle est pénible.", answer: "Ze is schattig. Maar soms is ze lastig." },
        //{ id: 274, question: "Qu'est-ce que vous aimez faire ensemble?", answer: "Wat doen jullie graag samen?" },
        //{ id: 275, question: "On aime regarder la télé.", answer: "We kijken graag tv." },
        //{ id: 276, question: "Tu as un animal domestique?", answer: "Heb jij een huisdier?" },
        //{ id: 277, question: "Oui, j'ai un chien et deux chats.", answer: "Ja, ik heb een hond en twee katten." },
        //{ id: 278, question: "Mon chien s'appelle Brownie et il est très vieux.", answer: "Mijn hond heet Brownie en hij is erg oud." },
        //{ id: 279, question: "Tu habites où?", answer: "Waar woon jij?" },
        //{ id: 280, question: "J'habite à Paris.", answer: "Ik woon in Parijs." },
        //{ id: 281, question: "Tu habites dans une maison?", answer: "Woon jij in een huis?" },
        //{ id: 282, question: "Non, j'habite dans un appartement.", answer: "Nee, ik woon in een flat." },
        //{ id: 283, question: "Comment tu trouves ta chambre?", answer: "Hoe vind jij jouw slaapkamer?" },
        //{ id: 284, question: "J'aime bien ma chambre, elle est grande.", answer: "Ik vind mijn slaapkamer leuk, hij is groot." },
        //{ id: 285, question: "Il y a un lit et un bureau.", answer: "Er staat een bed in en een bureau." },
        //{ id: 286, question: "Tu es souvent dans ta chambre?", answer: "Ben jij vaak in jouw slaapkamer?" },
        //{ id: 287, question: "Oui, pour discuter avec mes amis.", answer: "Ja, om te kletsen met mijn vrienden." },
        //{ id: 288, question: "Qu'est-ce que tu fais dans ta chambre?", answer: "Wat doe je in je kamer?" },
        //{ id: 289, question: "Je fais mes devoirs et j'écoute de la musique.", answer: "Ik maak huiswerk en ik luister naar muziek." },

        //// C: Nederlands - Frans
        //{ id: 290, question: "Heb je broers en zussen?", answer: "Tu as des frères et sœurs?" },
        //{ id: 291, question: "Ja, ik heb een zusje van tien.", answer: "Oui, j'ai une petite sœur de dix ans." },
        //{ id: 292, question: "Hoe heet zij?", answer: "Comment elle s'appelle?" },
        //{ id: 293, question: "Zij heet Samira.", answer: "Elle s'appelle Samira." },
        //{ id: 294, question: "Hoe heet zij?", answer: "Elle est comment?" },
        //{ id: 295, question: "Ze is schattig. Maar soms is ze lastig.", answer: "Elle est adorable. Mais, parfois elle est pénible." },
        //{ id: 296, question: "Wat doen jullie graag samen?", answer: "Qu'est-ce que vous aimez faire ensemble?" },
        //{ id: 297, question: "We kijken graag tv.", answer: "On aime regarder la télé." },
        //{ id: 298, question: "Heb jij een huisdier?", answer: "Tu as un animal domestique?" },
        //{ id: 299, question: "Ja, ik heb een hond en twee katten.", answer: "Oui, j'ai un chien et deux chats." },
        //{ id: 300, question: "Mijn hond heet Brownie en hij is erg oud.", answer: "Mon chien s'appelle Brownie et il est très vieux." },
        //{ id: 301, question: "Waar woon jij?", answer: "Tu habites où?" },
        //{ id: 302, question: "Ik woon in Parijs.", answer: "J'habite à Paris." },
        //{ id: 303, question: "Woon jij in een huis?", answer: "Tu habites dans une maison?" },
        //{ id: 304, question: "Nee, ik woon in een flat.", answer: "Non, j'habite dans un appartement." },
        //{ id: 305, question: "Hoe vind jij jouw slaapkamer?", answer: "Comment tu trouves ta chambre?" },
        //{ id: 306, question: "Ik vind mijn slaapkamer leuk, hij is groot.", answer: "J'aime bien ma chambre, elle est grande." },
        //{ id: 307, question: "Er staat een bed in en een bureau.", answer: "Il y a un lit et un bureau." },
        //{ id: 308, question: "Ben jij vaak in jouw slaapkamer?", answer: "Tu es souvent dans ta chambre?" },
        //{ id: 309, question: "Ja, om te kletsen met mijn vrienden.", answer: "Oui, pour discuter avec mes amis." },
        //{ id: 310, question: "Wat doe je in je kamer?", answer: "Qu'est-ce que tu fais dans ta chambre?" },
        //{ id: 311, question: "Ik maak huiswerk en ik luister naar muziek.", answer: "Je fais mes devoirs et j'écoute de la musique." }

        
        //// Chapitre A: Français - Néerlandais
        //{ id: 312, question: "je suis", answer: "ik volg" },
        //{ id: 313, question: "j'envoie", answer: "ik stuur" },
        //{ id: 314, question: "créer", answer: "maken" },
        //{ id: 315, question: "le compte", answer: "het account" },
        //{ id: 316, question: "utiliser", answer: "gebruiken" },
        //{ id: 317, question: "ajouter", answer: "toevoegen" },
        //{ id: 318, question: "laisser", answer: "achterlaten" },
        //{ id: 319, question: "le commentaire", answer: "het bericht" },
        //{ id: 320, question: "télécharger", answer: "downloaden" },
        //{ id: 321, question: "l'appli(cation) v", answer: "de applicatie" },
        //{ id: 322, question: "le message", answer: "het bericht" },
        //{ id: 323, question: "les gens", answer: "de mensen" },
        //{ id: 324, question: "les potes", answer: "de maten" },
        //{ id: 325, question: "célèbre", answer: "beroemd" },
        //{ id: 326, question: "numérique", answer: "digitaal" },
        //{ id: 327, question: "branché(e)", answer: "in de mode" },
        //{ id: 328, question: "démodé(e)", answer: "ouderwets" },
        //{ id: 329, question: "c'est-à-dire", answer: "dat wil zeggen" },
        //{ id: 330, question: "ça te dit?", answer: "heb je daar zin in?" },
        //{ id: 331, question: "il existe", answer: "er bestaat" },
        //{ id: 332, question: "je deviens", answer: "ik word" },
        //{ id: 333, question: "je viens de", answer: "ik heb zojuist" },
        //{ id: 334, question: "fais voir!", answer: "laat zien!" },
        //{ id: 335, question: "avant", answer: "vroeger" },
        //{ id: 336, question: "presque", answer: "bijna" },
        //{ id: 337, question: "tout le temps", answer: "de hele tijd" },
        //{ id: 338, question: "souvent", answer: "vaak" },
        //{ id: 339, question: "malheureusement", answer: "jammer genoeg" },
        //{ id: 340, question: "c'est dommage", answer: "dat is jammer" },
        //{ id: 341, question: "ce n'est pas grave", answer: "het is niet erg" },

        ///// Chapitre A: Néerlandais - Français
        //{ id: 342, question: "ik volg", answer: "je suis" },
        //{ id: 343, question: "ik stuur", answer: "j envoie" },
        //{ id: 344, question: "(aan)maken", answer: "creer" },
        //{ id: 345, question: "het account", answer: "le compte" },
        //{ id: 346, question: "gebruiken", answer: "utiliser" },
        //{ id: 347, question: "toevoegen", answer: "ajouter" },
        //{ id: 348, question: "achterlaten", answer: "laisser" },
        //{ id: 349, question: "het bericht", answer: "le commentaire" },
        //{ id: 350, question: "downloaden", answer: "telecharger" },
        //{ id: 351, question: "de app(licatie)", answer: "l application" },
        //{ id: 352, question: "het bericht", answer: "le message" },
        //{ id: 353, question: "de mensen", answer: "les gens" },
        //{ id: 354, question: "de maten", answer: "les potes" },
        //{ id: 355, question: "beroemd", answer: "celebre" },
        //{ id: 356, question: "digitaal", answer: "numerique" },
        //{ id: 357, question: "hip, in de mode", answer: "branche" },
        //{ id: 358, question: "ouderwets", answer: "demode" },
        //{ id: 359, question: "dat wil zeggen", answer: "c est-a-dire" },
        //{ id: 360, question: "heb je daar zin in?", answer: "ca te dit?" },
        //{ id: 361, question: "er bestaat/bestaan", answer: "il existe" },
        //{ id: 362, question: "ik word", answer: "je deviens" },
        //{ id: 363, question: "ik heb zojuist", answer: "je viens de" },
        //{ id: 364, question: "laat zien!", answer: "fais voir!" },
        //{ id: 365, question: "vroeger", answer: "avant" },
        //{ id: 366, question: "bijna", answer: "presque" },
        //{ id: 367, question: "de hele tijd", answer: "tout le temps" },
        //{ id: 368, question: "vaak", answer: "souvent" },
        //{ id: 369, question: "jammer genoeg", answer: "malheureusement" },
        //{ id: 370, question: "dat is jammer", answer: "c est dommage" },
        //{ id: 371, question: "het is niet erg", answer: "ce n est pas grave" },

        //// Chapitre B: Français - Néerlandais
        //{ id: 372, question: "la publicité", answer: "de reclame" },
        //{ id: 373, question: "l'entreprise v", answer: "de onderneming" },
        //{ id: 374, question: "le métier", answer: "het beroep" },
        //{ id: 375, question: "le salaire", answer: "het salaris" },
        //{ id: 376, question: "plus de", answer: "meer dan" },
        //{ id: 377, question: "environ", answer: "ongeveer" },
        //{ id: 378, question: "depuis", answer: "sinds" },
        //{ id: 379, question: "vrai", answer: "echt, waar" },
        //{ id: 380, question: "enregistrer", answer: "opnemen" },
        //{ id: 381, question: "fonctionner", answer: "functioneren" },
        //{ id: 382, question: "également", answer: "ook" },
        //{ id: 383, question: "actuellement", answer: "op dit moment" },
        //{ id: 384, question: "arrêter", answer: "stoppen" },
        //{ id: 385, question: "hésiter", answer: "twijfelen" },
        //{ id: 386, question: "montrer", answer: "laten zien" },
        //{ id: 387, question: "décider", answer: "besluiten" },
        //{ id: 388, question: "travailler", answer: "werken" },
        //{ id: 389, question: "participer à", answer: "meedoen aan" },
        //{ id: 390, question: "il faut", answer: "je moet" },
        //{ id: 391, question: "le choix", answer: "de keuze" },
        //{ id: 392, question: "l'inconvénient m", answer: "het nadeel" },
        //{ id: 393, question: "elle reçoit", answer: "zij ontvangt" },
        //{ id: 394, question: "ils suivent", answer: "zij volgen" },
        //{ id: 395, question: "s'occuper de", answer: "zich bezighouden" },

        ////// Chapitre B: Néerlandais - Français
        //{ id: 396, question: "de reclame", answer: "la publicite" },
        //{ id: 397, question: "de onderneming", answer: "l entreprise" },
        //{ id: 398, question: "het beroep", answer: "le metier" },
        //{ id: 399, question: "het salaris", answer: "le salaire" },
        //{ id: 400, question: "meer dan", answer: "plus de" },
        //{ id: 401, question: "ongeveer", answer: "environ" },
        //{ id: 402, question: "sinds", answer: "depuis" },
        //{ id: 403, question: "echt, waar", answer: "vrai" },
        //{ id: 404, question: "opnemen", answer: "enregistrer" },
        //{ id: 405, question: "functioneren", answer: "fonctionner" },
        //{ id: 406, question: "ook", answer: "egalement" },
        //{ id: 407, question: "op dit moment", answer: "actuellement" },
        //{ id: 408, question: "stoppen", answer: "arreter" },
        //{ id: 409, question: "twijfelen", answer: "hesiter" },
        //{ id: 410, question: "laten zien", answer: "montrer" },
        //{ id: 411, question: "besluiten", answer: "decider" },
        //{ id: 412, question: "werken", answer: "travailler" },
        //{ id: 413, question: "meedoen aan", answer: "participer a" },
        //{ id: 414, question: "je moet", answer: "il faut" },
        //{ id: 415, question: "de keuze", answer: "le choix" },
        //{ id: 416, question: "het nadeel", answer: "l'inconvenient m" },
        //{ id: 417, question: "zij ontvangt", answer: "elle recoit" },
        //{ id: 418, question: "zij volgen", answer: "ils suivent" },
        //{ id: 419, question: "zich bezighouden", answer: "s occuper de" },

        ////// Chapitre C: Français - Néerlandais
        //{ id: 420, question: "Quel est le code WiFi?", answer: "Wat is de wificode?" },
        //{ id: 421, question: "C'est ... et le mot de passe c'est ...", answer: "Het is ... en het wachtwoord is ..." },
        //{ id: 422, question: "Tu as Insta?", answer: "Heb je Insta?" },
        //{ id: 423, question: "Bien sûr, mon compte c'est ... Tu m'ajoutes?", answer: "Natuurlijk, mijn account is... Voeg je me toe?" },
        //{ id: 424, question: "Tu publies beaucoup de photos?", answer: "Post je veel foto's?" },
        //{ id: 425, question: "Oui, et je publie aussi des stories.", answer: "Ja, en ik post ook stories." },
        //{ id: 426, question: "Tu as combien de followers?", answer: "Hoeveel volgers heb je?" },
        //{ id: 427, question: "J'ai environ 200 followers.", answer: "Ik heb ongeveer 200 volgers." },
        //{ id: 428, question: "Tu suis aussi EnjoyPhoenix?", answer: "Volg je EnjoyPhoenix?" },
        //{ id: 429, question: "Non, je ne suis pas les stars.", answer: "Nee, ik volg geen sterren." },

        ////// Chapitre C: Néerlandais - Français
        //{ id: 430, question: "Wat is de wificode?", answer: "Quel est le code WiFi?" },
        //{ id: 431, question: "Het is ... en het wachtwoord is ...", answer: "C'est ... et le mot de passe c'est ..." },
        //{ id: 432, question: "Heb je Insta?", answer: "Tu as Insta?" },
        //{ id: 433, question: "Natuurlijk, mijn account is... Voeg je me toe?", answer: "Bien sûr, mon compte c'est ... Tu m'ajoutes?" },
        //{ id: 434, question: "Post je veel foto's?", answer: "Tu publies beaucoup de photos?" },
        //{ id: 435, question: "Ja, en ik post ook stories.", answer: "Oui, et je publie aussi des stories." },
        //{ id: 436, question: "Hoeveel volgers heb je?", answer: "Tu as combien de followers?" },
        //{ id: 437, question: "Ik heb ongeveer 200 volgers.", answer: "J'ai environ 200 followers." },
        //{ id: 438, question: "Volg je EnjoyPhoenix?", answer: "Tu suis aussi EnjoyPhoenix?" },
        //{ id: 439, question: "Nee, ik volg geen sterren.", answer: "Non, je ne suis pas les stars." },

        // Start here with the words from e_f.jpg

        //// Chapitre E: Français - Néerlandais
        //{ id: 440, question: "la meilleure amie", answer: "de beste vriendin" },
        //{ id: 441, question: "l'amitié v", answer: "de vriendschap" },
        //{ id: 442, question: "je la connais", answer: "ik ken haar" },
        //{ id: 443, question: "rencontrer", answer: "ontmoeten" },
        //{ id: 444, question: "ensemble", answer: "samen" },
        //{ id: 445, question: "marrant(e)", answer: "grappig" },
        //{ id: 446, question: "intelligent(e)", answer: "intelligent" },
        //{ id: 447, question: "sociable", answer: "sociaal" },
        //{ id: 448, question: "optimiste", answer: "optimistisch" },
        //{ id: 449, question: "faire du shopping", answer: "shoppen" },
        //{ id: 450, question: "regarder la télé", answer: "tv kijken" },
        //{ id: 451, question: "faire du sport", answer: "sporten" },
        //{ id: 452, question: "écouter de la musique", answer: "muziek luisteren" },
        //{ id: 453, question: "bavarder", answer: "kletsen" },
        //{ id: 454, question: "à l'école v", answer: "op school" },
        //{ id: 455, question: "dans mon quartier", answer: "in mijn wijk" },
        //{ id: 456, question: "chez des amis", answer: "bij vrienden" },
        //{ id: 457, question: "au club de sport", answer: "op de sportclub" },

        ////// Chapitre E: Néerlandais - Français
        //{ id: 458, question: "de beste vriendin", answer: "la meilleure amie" },
        //{ id: 459, question: "de vriendschap", answer: "l amitie" },
        //{ id: 460, question: "ik ken haar", answer: "je la connais" },
        //{ id: 461, question: "ontmoeten", answer: "rencontrer" },
        //{ id: 462, question: "samen", answer: "ensemble" },
        //{ id: 463, question: "grappig", answer: "marrant" },
        //{ id: 464, question: "intelligent", answer: "intelligent" },
        //{ id: 465, question: "sociaal", answer: "sociable" },
        //{ id: 466, question: "optimistisch", answer: "optimiste" },
        //{ id: 467, question: "shoppen", answer: "faire du shopping" },
        //{ id: 468, question: "tv kijken", answer: "regarder la tele" },
        //{ id: 469, question: "sporten", answer: "faire du sport" },
        //{ id: 470, question: "muziek luisteren", answer: "ecouter de la musique" },
        //{ id: 471, question: "kletsen", answer: "bavarder" },
        //{ id: 472, question: "op school", answer: "a l ecole" },
        //{ id: 473, question: "in mijn wijk", answer: "dans mon quartier" },
        //{ id: 474, question: "bij vrienden", answer: "chez des amis" },
        //{ id: 475, question: "op de sportclub", answer: "au club de sport" },

        ////// Chapitre F: Français - Néerlandais
        //{ id: 476, question: "l'arbre m", answer: "de boom" },
        //{ id: 477, question: "le verre", answer: "het glas" },
        //{ id: 478, question: "le gouter", answer: "het vieruurtje" },
        //{ id: 479, question: "le prénom", answer: "de voornaam" },
        //{ id: 480, question: "selon", answer: "naargelang, volgens" },
        //{ id: 481, question: "devant", answer: "voor (plaats)" },
        //{ id: 482, question: "certains", answer: "sommige" },
        //{ id: 483, question: "autrefois", answer: "vroeger" },
        //{ id: 484, question: "le siècle", answer: "de eeuw" },
        //{ id: 485, question: "l'invention v", answer: "de uitvinding" },
        //{ id: 486, question: "aider", answer: "helpen" },
        //{ id: 487, question: "penser", answer: "denken" },
        //{ id: 488, question: "la tête", answer: "het hoofd" },
        //{ id: 489, question: "les yeux m mv", answer: "de ogen" },
        //{ id: 490, question: "énervé(e)", answer: "boos" },
        //{ id: 491, question: "content(e)", answer: "tevreden" },

        ////// Chapitre F: Néerlandais - Français
        //{ id: 492, question: "de boom", answer: "l arbre" },
        //{ id: 493, question: "het glas", answer: "le verre" },
        //{ id: 494, question: "het vieruurtje", answer: "le gouter" },
        //{ id: 495, question: "de voornaam", answer: "le prenom" },
        //{ id: 496, question: "naargelang, volgens", answer: "selon" },
        //{ id: 497, question: "voor (plaats)", answer: "devant" },
        //{ id: 498, question: "sommige", answer: "certains" },
        //{ id: 499, question: "vroeger", answer: "autrefois" },
        //{ id: 500, question: "de eeuw", answer: "le siecle" },
        //{ id: 501, question: "de uitvinding", answer: "l invention" },
        //{ id: 502, question: "helpen", answer: "aider" },
        //{ id: 503, question: "denken", answer: "penser" },
        //{ id: 504, question: "het hoofd", answer: "la tete" },
        //{ id: 505, question: "de ogen", answer: "les yeux" },
        //{ id: 506, question: "boos", answer: "enerve" },
        //{ id: 507, question: "tevreden", answer: "content" },

        ////// Chapitre G: Français - Néerlandais
        //{ id: 508, question: "Qui est ton meilleur ami?", answer: "Wie is je beste vriend?" },
        //{ id: 509, question: "Mon meilleur ami, c'est Sam.", answer: "Mijn beste vriend is Sam." },
        //{ id: 510, question: "Je le connais depuis dix ans.", answer: "Ik ken hem sinds tien jaar." },
        //{ id: 511, question: "J'ai rencontré Sam au club de tennis.", answer: "Ik heb Sam op de tennisclub ontmoet." },
        //{ id: 512, question: "Pourquoi c'est ton meilleur ami?", answer: "Waarom is het je beste vriend?" },
        //{ id: 513, question: "Il est sympa et on peut parler de tout.", answer: "Hij is aardig en wij kunnen over alles praten." },
        //{ id: 514, question: "On aime jouer en ligne ensemble.", answer: "We spelen graag samen online." },
        //{ id: 515, question: "On se voit presque tous les jours.", answer: "Wij zien elkaar bijna elke dag." },

        // Start here with the words from chap2_ab.jpg and chap2_c.jpg

        //// Chapitre A: Français - Néerlandais
        //{ id: 516, question: "le journal", answer: "de krant" },
        //{ id: 517, question: "le sujet", answer: "het onderwerp" },
        //{ id: 518, question: "réfléchir", answer: "nadenken" },
        //{ id: 519, question: "raconte!", answer: "vertel!" },
        //{ id: 520, question: "j'avais", answer: "ik had" },
        //{ id: 521, question: "je voulais", answer: "ik wilde" },
        //{ id: 522, question: "je dois", answer: "ik moet" },
        //{ id: 523, question: "comme tu veux", answer: "zoals je wilt" },
        //{ id: 524, question: "le lendemain", answer: "de volgende dag" },
        //{ id: 525, question: "je me lève", answer: "ik sta op" },
        //{ id: 526, question: "en retard", answer: "te laat" },
        //{ id: 527, question: "plus tard", answer: "later" },
        //{ id: 528, question: "tôt", answer: "vroeg" },
        //{ id: 529, question: "les horaires m mv", answer: "de tijden" },
        //{ id: 530, question: "au lieu de", answer: "in plaats van" },
        //{ id: 531, question: "faire la grasse matinée", answer: "uitslapen" },
        //{ id: 532, question: "se relaxer", answer: "zich ontspannen" },
        //{ id: 533, question: "dessiner", answer: "tekenen" },
        //{ id: 534, question: "lire", answer: "lezen" },
        //{ id: 535, question: "faire du théâtre", answer: "toneelspelen" },
        //{ id: 536, question: "jouer de la guitare", answer: "gitaar spelen" },
        //{ id: 537, question: "jouer du piano", answer: "piano spelen" },
        //{ id: 538, question: "faire des photos", answer: "fotograferen" },
        //{ id: 539, question: "bête", answer: "dom" },
        //{ id: 540, question: "embêtant(e)", answer: "vervelend" },
        //{ id: 541, question: "j'ai horreur de", answer: "ik vind ... vreselijk" },
        //{ id: 542, question: "je me suis trompé(e)", answer: "ik heb me vergist" },
        //{ id: 543, question: "oublier", answer: "vergeten" },
        //{ id: 544, question: "avoir envie de", answer: "zin hebben in" },
        //{ id: 545, question: "venir chez moi", answer: "bij mij komen" },

        ////// Chapitre A: Néerlandais - Français
        //{ id: 546, question: "de krant", answer: "le journal" },
        //{ id: 547, question: "het onderwerp", answer: "le sujet" },
        //{ id: 548, question: "nadenken", answer: "reflechir" },
        //{ id: 549, question: "vertel", answer: "raconte" },
        //{ id: 550, question: "ik had", answer: "j avais" },
        //{ id: 551, question: "ik wilde", answer: "je voulais" },
        //{ id: 552, question: "ik moet", answer: "je dois" },
        //{ id: 553, question: "zoals je wilt", answer: "comme tu veux" },
        //{ id: 554, question: "de volgende dag", answer: "le lendemain" },
        //{ id: 555, question: "ik sta op", answer: "je me leve" },
        //{ id: 556, question: "te laat", answer: "en retard" },
        //{ id: 557, question: "later", answer: "plus tard" },
        //{ id: 558, question: "vroeg", answer: "tot" },
        //{ id: 559, question: "de tijden", answer: "les horaires" },
        //{ id: 560, question: "in plaats van", answer: "au lieu de" },
        //{ id: 561, question: "uitslapen", answer: "faire la grasse matinee" },
        //{ id: 562, question: "zich ontspannen", answer: "se relaxer" },
        //{ id: 563, question: "tekenen", answer: "dessiner" },
        //{ id: 564, question: "lezen", answer: "lire" },
        //{ id: 565, question: "toneelspelen", answer: "faire du theatre" },
        //{ id: 566, question: "gitaar spelen", answer: "jouer de la guitare" },
        //{ id: 567, question: "piano spelen", answer: "jouer du piano" },
        //{ id: 568, question: "fotograferen", answer: "faire des photos" },
        //{ id: 569, question: "dom", answer: "bete" },
        //{ id: 570, question: "vervelend", answer: "embetant" },
        //{ id: 571, question: "ik vind ... vreselijk", answer: "j ai horreur de" },
        //{ id: 572, question: "ik heb me vergist", answer: "je me suis trompe" },
        //{ id: 573, question: "vergeten", answer: "oublier" },
        //{ id: 574, question: "zin hebben in", answer: "avoir envie de" },
        //{ id: 575, question: "bij mij komen", answer: "venir chez moi" },

        ////// Chapitre B: Français - Néerlandais
        //{ id: 576, question: "le but", answer: "het doel" },
        //{ id: 577, question: "le jeu", answer: "het spel" },
        //{ id: 578, question: "le début", answer: "het begin" },
        //{ id: 579, question: "avoir peur de", answer: "bang zijn voor" },
        //{ id: 580, question: "sans", answer: "zonder" },
        //{ id: 581, question: "quand", answer: "wanneer" },
        //{ id: 582, question: "apprendre", answer: "leren" },
        //{ id: 583, question: "commencer", answer: "beginnen" },
        //{ id: 584, question: "fort(e)", answer: "sterk" },
        //{ id: 585, question: "faible", answer: "zwak" },
        //{ id: 586, question: "facile", answer: "makkelijk" },
        //{ id: 587, question: "difficile", answer: "moeilijk" },
        //{ id: 588, question: "faire du cyclisme", answer: "wielrennen" },
        //{ id: 589, question: "faire des randonnées", answer: "wandelen" },
        //{ id: 590, question: "faire de la voile", answer: "zeilen" },
        //{ id: 591, question: "faire de l'escalade v", answer: "klimmen" },

        ////// Chapitre B: Néerlandais - Français
        //{ id: 592, question: "het doel", answer: "le but" },
        //{ id: 593, question: "het spel", answer: "le jeu" },
        //{ id: 594, question: "het begin", answer: "le debut" },
        //{ id: 595, question: "bang zijn voor", answer: "avoir peur de" },
        //{ id: 596, question: "zonder", answer: "sans" },
        //{ id: 597, question: "wanneer, toen", answer: "quand" },
        //{ id: 598, question: "leren", answer: "apprendre" },
        //{ id: 599, question: "beginnen", answer: "commencer" },
        //{ id: 600, question: "sterk", answer: "fort" },
        //{ id: 601, question: "zwak, slap", answer: "faible" },
        //{ id: 602, question: "makkelijk", answer: "facile" },
        //{ id: 603, question: "moeilijk", answer: "difficile" },
        //{ id: 604, question: "wielrennen", answer: "faire du cyclisme" },
        //{ id: 605, question: "wandelen", answer: "faire des randonnees" },
        //{ id: 606, question: "zeilen", answer: "faire de la voile" },
        //{ id: 607, question: "klimmen", answer: "faire de l escalade" },

        ////// Chapitre C: Français - Néerlandais
        //{ id: 608, question: "Qu'est-ce que tu vas faire demain?", answer: "Wat ga je morgen doen?" },
        //{ id: 609, question: "Demain matin, je vais faire la grasse matinée.", answer: "Morgenochtend ga ik uitslapen." },
        //{ id: 610, question: "Et après?", answer: "En daarna?" },
        //{ id: 611, question: "L'après-midi, je vais aller en ville avec mes copains.", answer: "'s Middags ga ik met mijn vrienden naar de stad." },
        //{ id: 612, question: "Qu'est-ce que tu vas faire d'autre ce weekend?", answer: "Wat ga je nog meer doen dit weekend?" },
        //{ id: 613, question: "Je vais regarder des séries.", answer: "Ik ga series kijken." },
        //{ id: 614, question: "Quelle est ta série préférée?", answer: "Wat is je lievelingsserie?" },
        //{ id: 615, question: "C'est «Le bureau des légendes».", answer: "Dat is Le bureau des légendes." },

        ////// Chapitre C: Néerlandais - Français
        //{ id: 616, question: "Wat ga je morgen doen?", answer: "Qu'est-ce que tu vas faire demain?" },
        //{ id: 617, question: "Morgenochtend ga ik uitslapen.", answer: "Demain matin, je vais faire la grasse matinee." },
        //{ id: 618, question: "En daarna?", answer: "Et apres?" },
        //{ id: 619, question: "'s Middags ga ik met mijn vrienden naar de stad.", answer: "L'apres-midi, je vais aller en ville avec mes copains." },
        //{ id: 620, question: "Wat ga je nog meer doen dit weekend?", answer: "Qu'est-ce que tu vas faire d'autre ce weekend?" },
        //{ id: 621, question: "Ik ga series kijken.", answer: "Je vais regarder des series." },
        //{ id: 622, question: "Wat is je lievelingsserie?", answer: "Quelle est ta serie preferee?" },
        //{ id: 623, question: "Dat is Le bureau des légendes.", answer: "C'est Le bureau des legendes." },

        ];

    // Create a shuffled version of the flashcards
    let shuffledCards: { id: number; question: string; answer: string }[] = [];

    // Fisher-Yates shuffle algorithm function
    function shuffleArray(array: any) {
        // Create a copy of the original array to avoid modifying it
        const arrayCopy = [...array];
        // Start from the last element and swap it with a randomly selected element
        for (let i = arrayCopy.length - 1; i > 0; i--) {
            // Pick a random index from 0 to i
            const j = Math.floor(Math.random() * (i + 1));
            // Swap elements at i and j
            [arrayCopy[i], arrayCopy[j]] = [arrayCopy[j], arrayCopy[i]];
        }
        return arrayCopy;
    }

    // Initialize shuffled cards when component loads
    shuffledCards = shuffleArray(flashCards);

    // Keep track of the current card index
    let currentCardIndex = 0;

    // State for tracking points system and test progress
    let points = 0;
    let attempted = 0;
    let incorrectCards: { id: number; question: string; answer: string }[] = [];
    let isTestCompleted = false;

    // Function to go to the next card
    function nextCard() {
        if (currentCardIndex < shuffledCards.length - 1) {
            currentCardIndex++;
        }
    }

    // Function to go to the previous card
    function prevCard() {
        if (currentCardIndex > 0) {
            currentCardIndex--;
        }
    }

    // Function to update points when an answer is submitted
    function handleAnswerSubmit(event: any) {
        const isCorrect = event.detail.isCorrect;
        const currentCard = shuffledCards[currentCardIndex];
        attempted++;

        if (isCorrect) {
            points++; // Add 1 point for correct answer

            // Set a 2-second delay for correct answers before moving to the next card or finishing
            setTimeout(() => {
                if (currentCardIndex < shuffledCards.length - 1) {
                    nextCard();
                } else {
                    isTestCompleted = true;
                }
            }, 2000);
        } else {
            // Track incorrectly answered card (avoiding duplicates)
            if (!incorrectCards.some((card) => card.id === currentCard.id)) {
                incorrectCards = [...incorrectCards, currentCard];
            }

            // Set a 5-second delay for incorrect answers before moving to the next card or finishing
            setTimeout(() => {
                if (currentCardIndex < shuffledCards.length - 1) {
                    nextCard();
                } else {
                    isTestCompleted = true;
                }
            }, 5000);
        }
    }

    // Option 1: Repeat only the incorrectly answered words
    function repeatIncorrectCards() {
        shuffledCards = shuffleArray(incorrectCards);
        incorrectCards = [];
        currentCardIndex = 0;
        points = 0;
        attempted = 0;
        isTestCompleted = false;
    }

    // Option 2: Retake the entire test
    function retakeFullTest() {
        shuffledCards = shuffleArray(flashCards);
        incorrectCards = [];
        currentCardIndex = 0;
        points = 0;
        attempted = 0;
        isTestCompleted = false;
    }
</script>

<main>
    <div class="container">
        <h1>Flash Cards Frans</h1>

        <div class="score-container">
            <p>Punten: {points} (Geprobeerd: {attempted})</p>
        </div>

        {#if !isTestCompleted}
            <div class="card-container">
                <FlashCard
                    flashCard={shuffledCards[currentCardIndex]}
                    on:answerSubmitted={handleAnswerSubmit}
                />
            </div>

            <div class="navigation">
                <button on:click={prevCard} disabled={currentCardIndex === 0}
                    >Vorige</button
                >
                <span class="card-counter"
                    >{currentCardIndex + 1} / {shuffledCards.length}</span
                >
                <button
                    on:click={nextCard}
                    disabled={currentCardIndex === shuffledCards.length - 1}
                    >Volgende</button
                >
            </div>
        {:else}
            <div class="end-screen">
                <h2>Toets afgerond! 🎉</h2>
                <p>
                    Je hebt {points} van de {shuffledCards.length} woorden goed beantwoord.
                </p>

                <div class="end-options">
                    {#if incorrectCards.length > 0}
                        <button on:click={repeatIncorrectCards}>
                            Foute woorden herhalen ({incorrectCards.length})
                        </button>
                    {/if}
                    <button on:click={retakeFullTest}>
                        Hele toets opnieuw maken
                    </button>
                </div>
            </div>
        {/if}
    </div>
</main>

<style>
    :global(body) {
        background-color: #10abb4;
        color: #004c50;
        margin: 0;
        padding: 0;
        font-family:
            -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen-Sans,
            Ubuntu, Cantarell, "Helvetica Neue", sans-serif;
    }

    .container {
        display: flex;
        flex-direction: column;
        align-items: center;
        max-width: 800px;
        margin: 0 auto;
        padding: 20px;
        background-color: white;
        border-radius: 12px;
        box-shadow: 0 4px 12px rgba(0, 76, 80, 0.1);
    }

    h1 {
        color: #004c50;
        margin-bottom: 20px;
        font-weight: 700;
        text-align: center;
    }

    .score-container {
        margin-bottom: 20px;
        font-size: 1.2rem;
        font-weight: bold;
        color: #004c50;
        background-color: rgba(16, 171, 180, 0.1);
        padding: 8px 16px;
        border-radius: 8px;
    }

    .card-container {
        width: 100%;
        margin-bottom: 20px;
    }

    .navigation {
        display: flex;
        justify-content: space-between;
        align-items: center;
        width: 100%;
        max-width: 400px;
        padding: 10px;
        background-color: rgba(0, 147, 156, 0.05);
        border-radius: 8px;
    }

    button {
        background-color: #00939c;
        color: white;
        border: none;
        padding: 10px 20px;
        text-align: center;
        text-decoration: none;
        display: inline-block;
        font-size: 16px;
        margin: 4px 2px;
        cursor: pointer;
        border-radius: 4px;
        transition: all 0.3s ease;
        font-weight: 500;
        box-shadow: 0 2px 4px rgba(0, 76, 80, 0.2);
    }

    button:hover {
        background-color: #10abb4;
        transform: translateY(-2px);
        box-shadow: 0 4px 8px rgba(0, 76, 80, 0.3);
    }

    button:disabled {
        background-color: rgba(0, 147, 156, 0.3);
        cursor: not-allowed;
        box-shadow: none;
        transform: none;
    }

    .card-counter {
        font-size: 1rem;
        color: #502000;
        font-weight: 600;
        background-color: rgba(156, 62, 0, 0.1);
        padding: 4px 10px;
        border-radius: 4px;
    }

    .end-screen {
        width: 100%;
        text-align: center;
        padding: 25px;
        background-color: rgba(0, 147, 156, 0.05);
        border-radius: 10px;
        border: 2px solid #10abb4;
        box-sizing: border-box;
    }

    .end-screen h2 {
        color: #004c50;
        margin-top: 0;
        margin-bottom: 12px;
    }

    .end-screen p {
        font-size: 1.1rem;
        margin-bottom: 24px;
    }

    .end-options {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 12px;
    }
</style>
