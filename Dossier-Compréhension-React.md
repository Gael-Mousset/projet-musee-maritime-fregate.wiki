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

- Exemple avec le composant `<BoatDetails />` affiché sur la route `/boats/{id}` et faisant le rendu de  plusieurs composants :  

```js
const BoatDetails = () => {

    [...]

    return (
        <>
            <BoatHeader boat={boat} />
            <BoatDescription boat={boat} />
            <BoatHistory boat={boat} />
            <BoatCharacteristics boat={boat} />
            <BoatTestimonials boat={boat} />
            <div className="scheduleButtonContainer">
                <a href={"/boats/"+id+"/schedule"} className="scheduleButton">Planning<span className="arrow"><ArrowForwardIcon/></span></a>
            </div>
        </>

    )
}

export default BoatDetails
```

- Le rendu du composant est réalisé par la fonction return() 

- On observe notamment qu'un attribut `boat` est passé en paramètre des composant ce qui va permettre de leur envoyer des données (ici des données sur le bateau).

- Exemple avec le composant `<BoatTestimonials />` :

```js
//Composant affichant la partie sur les témoignages d'un bateau
//On récupère les données d'un bateau de l'API en paramètre du composant pour les afficher

const BoatTestimonials = (props) => {

    let renderTestimonials; //Affichage des témoignages

    /* Dès que les données de l'API sont reçues,
    *  affichage de l'auteur et du titre du témoignages,
    *  puis le contenu du témoignage soit une histoire, soit une image, soit un audio
    * */
    if (props !== undefined)
    {
        if (props.boat.testimonials !== undefined)
        {
            renderTestimonials = props.boat.testimonials.map((testimonial, index) => {
                return (
                    <div key={index} className="dataContentContainer">
                        <div className="dataContentTitleContainer">
                            {
                                (testimonial.picture)?<>{"Photo de "}{testimonial.author}</> :<>{testimonial.author}</>
                            }
                        </div>
                        <p className="testimonialTitle">{testimonial.title}</p>
                        {
                            (testimonial.story)?<p className="testimonialStory">{testimonial.story}</p> :<></>
                        }
                        {
                            (testimonial.picture)?<><div className="testimonialPicture"><img src={"../"+testimonial.picture} alt="image du témoignage"/></div></> :<></>
                        }
                        {
                            (testimonial.audio)?<audio className="testimonialAudio" src={"../"+testimonial.audio} controls preload="auto" /> :<></>
                        }
                    </div>
                )
            })
        }
    }

    return (
        <>
            <div id="WithBarre">
                <div id="SousTitle">
                    <h1>Témoignages</h1>
                </div>
                <div id="Barre"> </div>
            </div>
            <div className="testimonialsContainer">
                {renderTestimonials}
            </div>
        </>
    )
}

export default BoatTestimonials
```

- `props` permet de traiter les données reçues en paramètre du composant (ici un tableau de  témoignages qui est ensuite parcouru pour en afficher les éléments)      

# Utilisation de l'API (useState, useEffect)

La fonction `useEffect` permet de contenir du code "imperatif" or ici il sert à appeler l'API grâce à la fonction `fetch` ou l'on spécifie l’URL requise pour faire appelle à une API, puis grâce à la fonction `then` on transforme la réponse en `Json` pour que l'on puisse l'exploiter, et on met les valeurs reçues en l’occurrence ici tous les bateaux dans la variable voulu.

Une fois toute la base de donnée mise en place nous avons pu la récupérer grâce à la fonction useEffect :

```JS
    //fonction qui permet de recuperer tout les bateaux
    useEffect(()=>{
        fetch("http://localhost:8000/api/boats.json")
            .then(response => response.json())
            .then((value) => {
                setBoats(value);
            })
        },
        [])
```

Mais lorsqu'on appelle l’API pour recevoir tous les bateaux nous avons besoins de les stocker avec la fonction `useState` <br/> <br/>

La fonction `useState` permet de renvoyer une valeur d'état local (ici `boats`) et permet également de mettre à jour celle-ci, de base c'est initialiser avec du vide puis, grâce à la variable `setBoats` et ensuite d'effectuer le rendu de ces données dans le composant.

```JS
let [boats, setBoats] = useState([]);
```
Lorsque tout cela est effectué, il nous suffit de parcourir tous les bateaux grâce à la fonction `map` mais attention il faut penser à mettre une clé unique pour chaque bateau de la map en utilisant la variable `index`

```JS
const renderedBoats = boats.map((boat, index )=>{
            return(
            ...

            )
        });

```