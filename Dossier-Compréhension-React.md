# Routage React

Le routage en `React` permet de définir des URL dynamiques réalisant le rendu de différents composant selon le chemin spécifié 

### Routage de notre projet :

```js
<BrowserRouter>
        <div className="App">
          <Routes>
              <Route path="/" element={<Layout />}>
                  <Route index element={<Home />}/>
                  <Route path="weather" element={<WeatherPage />}/>
                  <Route path="picture_gallery" element={<PictureGalleryPage />}/>
                  <Route path="boats" element={<BoatLayout />}>
                      <Route index element={<BoatsListPage />}/>
                      <Route path=":boatId" element={<BoatDetailsLayout />}>
                          <Route index element={<BoatDetails />} />
                          <Route path="schedule" element={<Schedule />}/>
                      </Route>
                  </Route>
                  <Route path="*" element={<><p>ERREUR : Aucune route correspondante</p></>} />
              </Route>
          </Routes>
        </div>
</BrowserRouter>
```

- Le composant `<BrowserRouter>` utilise l'`History API` d'`HTML5` pour surveiller l’historique du routage 

- Le composant `<Routes>` contient toutes les routes du routage

- Le composant `<Route>` définit une relation (mapping) entre une URL et un composant. Cela signifie que lorsqu'un utilisateur se rend sur l'URL spécifié dans l'attribut `path`, le composant spécifié dans l'attribut `element` lui est affiché.

- Une route dite "parent" contient toujours un élément de type `Layout` permettant de faire le rendu de ces routes dites "enfants"

- Lorsque l'attribut `path` contient `:` cela veut dire que c'est une route paramétrée (ex : `:boatId` qui varie selon l'id du bateau requis). De plus, s'il contient `*` alors le composant associé sera affiché sur toutes les pages.

# Découpage en composant React

Dans notre projet, chaque route était associée à un composant dit "principal" servant à faire le rendu global de la page. <br/> Ce composant pouvait contenir des composant dit "enfant" affichant des éléments spécifiques de la page.

- Exemple avec la page   

# Utilisation de l'API (useState, useEffect)