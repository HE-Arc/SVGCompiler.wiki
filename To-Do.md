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

# Sementique
- [ ] Vérification des attributs des shapes
- [ ] Vérification des types des variables lors de l'affectations
- [ ] Vérification des types des expressions évaluée dans les structures -> if(boolean) ok, if(integer) not ok

# Threader
- [ ] Coutures des noeuds simples
- [ ] Couture du IfNode
- [ ] Couture du LoopNode

# Interpretor
- [ ] Parcourir l'arbre cousu et générer le
