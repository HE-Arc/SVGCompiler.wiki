- Pas besoin de faire l'analyse sémantique en construisant l'AST, p. ex des trucs du genre `$b=3<4;` on gèrera dans l'analyse sémantique, et pour construire l'AST le `3<4` sera comme "expression"
- Faut pas trop compliquer l'analyse syntaxique en ajoutant pleins de règles, on gérera l'aiguillage dans la partie AST

# Lexemes
- [x] détection général

# Parser
- [x] noeuds simples (ie : draw)
- [x] déclaration de variable
- [x] affectations de variable
- [x] while
- [x] if
- [ ] elseif -> idée d'implem : IfNode Recursives en cascade (pas urgent)
- [ ] for -> idée d'implem : LoopNode (pas urgent)
- [x] modulo binary operator
- [x] random binary operator

# Sementique
- [x] Vérification des attributs des shapes
- [x] Vérification des types des variables lors de l'affectations
- [x] Vérification des types des expressions évaluée dans les structures -> if(boolean) ok, if(integer) not ok

# Threader
- [x] Coutures des noeuds simples
- [x] Couture du LoopNode
- [x] Couture du IfNode

# Interpretor
- [x] Classes pour les formes SVG
- [x] Parcourir l'arbre cousu et générer le fichier SVG

# Rapport
- [] Liste des potentielles amélioration et bref analyse de comment on aurait fait + c'est facile de faire un for à partir du while vu notre structure (pareil pour le elseif, operation affectation genre +=),
