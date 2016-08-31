#Recipe service
This is the frontend webservice for creating, updating and finding recipes. 
It relies on the [Recipe Storage Service](https://github.com/introsde-mmascotti/recipe_storage_service).

## WSDL location
``` https://isdemm-recipe-service.herokuapp.com?wsdl ```  

#Objects
The Recipe Service uses the objects defined by the 
[Recipe Storage Service](https://github.com/introsde-mmascotti/recipe_storage_service/wiki#objects).

#Methods
``` List<Recipe> findRecipe(String search_item, String author) ```  
Finds a recipe name by *search_item* of the specified *author*. If the author is '*null*', all recipes in the database are scanned. Returns a list of matching recipes.  

``` List<Ingredient> findIngredient(String search_term) ```  
Finds an ingredient by *search_item*. Returns a list of matching ingredients.  

``` Recipe createInstantRecipe(String name, Ingredient ingredient) ```  
Creates and returns a recipe in the database that consists only of the specified ingredient. This is a simple way to create a recipe for an instant meal that is buyed, maybe heated up, but consumed as is without adding further ingredients. 
Examples: burgers, cookies, drinks, fruits, ...

``` Recipe saveRecipe(Recipe recipe) ```  
Saves and returns the specified recipe. This method can be used for creating a new recipe or updating an existing one.  

``` Recipe updateRecipeIngredients(Recipe r, Ingredient ingr, Double amount) ```  
Changes the *amount* of the specified ingredient *ingr* in the recipe *r*. This method can be use to add a new ingredient 
and to update the amount of an existing ingredient as well as removing an ingredient of the recipe. To remove an ingredient the amount must be set to zero. Updating  the ingredients causes updating the calories of the recipe.