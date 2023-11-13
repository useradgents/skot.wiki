# BusinessModel

Les BusinessModels portent la majeur partie de la logique de l'application. c'est eux qui vont faire appel au webservice ou gerer la plupart des skdata necessaire dans l'app.
Comme toujours il y a une interface et son implementation afin de garder une abstraction. ça permet de garder notamment les SKData modifiable uniquement dans le BusinessModel pour limiter les mauvais usages.
Le business peut être lié à un SKState, le state sera alors passé en parametre, et permet donc d'acceder à toutes les valeurs presentes dans le state, ainsi qu'aux autres BM de ce state ou des state parents.

Il peut-être vu comme un ensemble de useCase lié à un même Business, par exemple Un AccountBM s'occupera de tout ce qui est lié au compte de l'utilisateur, modification des informations, du mot de passes, de l'avatar...
