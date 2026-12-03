animal(fish).
animal(monkey).
animal(polar_bear).
animal(camel).
animal(pigeon).

animal_profile(fish, cool, sea, gills).
animal_profile(monkey,warm, forest, long_tail).
animal_profile(polar_bear,cold, arctic, thick_fur).            
animal_profile(camel,hot, desert, hump).
animal_profile(pigeon,warm, buildings,wings).

live_in_habitat(Animal, Habitat) :- animal(Animal), animal_profile(Animal, _, Habitat,_).
live_in_climate(Animal, Climate) :- animal(Animal), animal_profile(Animal, Climate, _,_).
has_characteristic(Animal, Characteristic) :- animal(Animal), animal_profile(Animal,_, _, Characteristic).
is_suited_for(Animal,Climate, Habitat) :- animal(Animal), animal_profile(Animal, Climate, Habitat,_).
recommend_habitat(Animal, Habitat, Explanation) :- animal(Animal), animal_profile(Animal,_, Habitat, _), Explanation ='Habitat matches animal profile'.
classify_habitat(Y,Z):-has_characteristic(X,Y),live_in_habitat(X,Z).

dfs_classify(Characteristic, Habitat) :-
    Stack = [fish, monkey, polar_bear, camel, pigeon],
    dfs_search(Stack, [], Characteristic, Habitat).
dfs_search([], _, _, _) :-
    fail.
dfs_search([Animal|Rest], Closed, Characteristic, Habitat) :-    
        (animal_profile(Animal, _, Habitat, Characteristic)
    ->
        true
    ;
        dfs_search(Rest, [Animal|Closed], Characteristic, Habitat)
    ).

