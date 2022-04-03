# Routage React

```React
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

# Composant React

# Utilisation de l'API (useState, useEffect) 