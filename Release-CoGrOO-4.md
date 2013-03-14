# CoGrOO 4.0.0

- Alguns checkers estão dando exception. Melhorar tratamento e logs. (dificuldade 1/5)

- Preparar Comunidade para Cogroo 4. (dificuldade 2/5)

- Melhorar XML de regras para tirar falsos positivos (dificuldade 3/5 - é fácil, mas tem muitas regras)

- Criar formulário de criação e edição de regras no Comunidade (dificuldade 3/5)

  Algo inicialmente simples e semelhante ao LT: http://www.languagetool.org/ruleeditor/

  Sofisticar para usar tags, lema, referências etc.

- Acabar o WordCombinationChecker: não funciona por exemplo para Namorar (em casa)

- Arrumar convenções de código (ComponentFactoryI)

# CoGrOO 4.1.0

- Comunidade - exibir por TPs e FPs vindos de corpus (Metro, Bosque, PROBI e Wiki) para cada regra, inclusive as que estão sendo criadas. (dificuldade 3/5)

  Poderia criar um webservice para não sobrecarregar o servidor? Manda um texto e um Corpus, e retorna uma lista de errors encontrados...


# CoGrOO 4.2.0

* Um novo Checker usando motor de regras 3rd (dificuldade 4/5)
  
  Drools: https://github.com/celi-uim/uima-drools
  
  TextMarker (UIMA Sandbox): http://sourceforge.net/projects/textmarker | http://tmwiki.informatik.uni-wuerzburg.de/ | http://svn.apache.org/repos/asf/uima/sandbox/trunk/TextMarker

   Elaborar um editor online para a sintaxe desse motor 3rd (dificuldade 4/5)

-- 