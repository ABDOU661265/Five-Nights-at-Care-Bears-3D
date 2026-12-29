Five Nights at Care Bears - version iOS (.ipa) via GitHub Actions
==================================================================

1) Sur github.com, cree un nouveau depot (bouton "New" / "New repository"),
   nomme-le par exemple "five-nights-ios". NE COCHE PAS "Add a README"
   (le depot doit rester vide).

2) Dezippe projet-ios-github.zip sur ton PC. Dans le depot GitHub, clique
   "uploading an existing file", puis glisse le CONTENU du dossier
   (www, ios, .github, package.json, capacitor.config.json, etc. -
   pas le dossier lui-meme), puis "Commit changes".

3) Onglet "Actions" du depot : le robot "Build IPA (non signe)" se lance
   tout seul (et aussi a chaque push). Attends la fin (~5-10 min), puis en
   bas de la page du run, telecharge l'artefact "FiveNightsAtCareBears-ipa" :
   c'est un zip qui contient FiveNightsAtCareBears.ipa.

4) L'IPA est NON SIGNE : installe-le sur ton iPhone avec AltStore ou
   Sideloadly (sur PC/Mac, connexion a ton Apple ID requise pour signer).
