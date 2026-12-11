# OSINT géospatial : imagerie, trafic, satellites, météo, conflits et géopolitique

Dec 11, 2026 · @Genovefa

Ce document recense les outils OSINT géospatiaux par thème, de l'analyse d'images à la géopolitique. Pour vérifier une information, croisez toujours au moins deux sources de natures différentes (image, trafic, satellite, témoignage).

## 1. IMINT : analyse d'images et géolocalisation

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [Google Lens](https://lens.google.com) | Recherche d'image inversée et reconnaissance d'objets. | Très bon pour les lieux, objets et texte dans l'image. | Gratuit |
| [Yandex Images](https://yandex.com/images) | Recherche d'image inversée. | Souvent le meilleur pour les visages, façades et paysages en Europe de l'Est. | Gratuit |
| [Bing Visual Search](https://www.bing.com/visualsearch) | Recherche d'image inversée de Microsoft. | Utile en complément de Google et Yandex. | Gratuit |
| [TinEye](https://tineye.com) | Recherche d'image inversée par correspondance exacte. | Retrouve la première occurrence et les versions modifiées. | Gratuit limité, payant |
| [PimEyes](https://pimeyes.com) | Recherche faciale. | Très sensible en matière de vie privée, usage encadré par le RGPD. | Payant |
| [InVID-WeVerify](https://www.invid-project.eu/tools-and-services/invid-verification-plugin/) | Extension de vérification de vidéos et d'images. | Extraction d'images clés, recherche inversée, analyse de métadonnées, loupe. | Gratuit |
| [FotoForensics](https://fotoforensics.com) | Analyse forensique d'images. | Error Level Analysis, métadonnées. | Gratuit |
| [Forensically](https://29a.ch/photo-forensics/) | Boîte à outils d'analyse d'images dans le navigateur. | Clone detection, ELA, extraction de métadonnées. | Gratuit |
| [GeoSpy](https://geospy.ai) | Estimation de localisation par IA à partir d'une photo. | Piste de départ, à vérifier systématiquement. | Gratuit limité, payant |
| [Picarta](https://picarta.ai) | Géolocalisation de photo par IA. | Piste de départ, résultats à confirmer. | Gratuit limité |
| [Mapillary](https://www.mapillary.com) | Photos de rues collaboratives. | Vérifier un lieu au niveau de la rue, hors zones couvertes par Google. | Gratuit |
| [KartaView](https://kartaview.org) | Photos de rues collaboratives. | Alternative ouverte à Street View. | Gratuit |
| [Google Street View / Earth](https://earth.google.com) | Vues au sol et images aériennes historiques. | Imagerie historique, calcul d'ombres, comparaison dans le temps. | Gratuit |
| [SunCalc](https://www.suncalc.org) | Position du soleil et direction des ombres. | Vérifier l'heure et l'orientation d'une prise de vue. | Gratuit |
| [ShadowCalculator](https://www.shadowcalculator.eu) | Calcul d'ombres sur la carte. | Datation d'une image par l'ombre. | Gratuit |
| [Overpass Turbo](https://overpass-turbo.eu) | Requêtes sur les données OpenStreetMap. | Trouver des combinaisons d'éléments (pont, rivière, bâtiment) pour localiser une scène. | Gratuit |
| [Bellingcat Online Investigation Toolkit](https://bellingcat.gitbook.io/toolkit) | Catalogue d'outils tenu par Bellingcat. | Point de départ pour choisir un outil par tâche. | Gratuit |
| [Wayback Machine](https://web.archive.org) | Archives de pages web et de médias. | Retrouver des publications supprimées. | Gratuit |

## 2. SIG et cartographie

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [QGIS](https://qgis.org) | SIG de bureau open source. | Référence libre : couches vecteur et raster, plugins, analyse spatiale. | Gratuit |
| [OpenStreetMap](https://www.openstreetmap.org) | Base cartographique collaborative mondiale. | Données ouvertes, détail local parfois supérieur aux cartes commerciales. | Gratuit |
| [Overpass Turbo](https://overpass-turbo.eu) | Interface de requête sur OSM. | Extraction ciblée d'objets géographiques. | Gratuit |
| [Google Earth Pro](https://earth.google.com) | Visualisation 3D et imagerie historique. | Mesures, couches temporelles, import KML. | Gratuit |
| [Sentinel Hub EO Browser](https://apps.sentinel-hub.com/eo-browser/) | Navigateur d'imagerie satellite. | Sentinel, Landsat et autres, comparaison de dates, indices (NDVI). | Gratuit limité, payant |
| [Copernicus Browser](https://browser.dataspace.copernicus.eu) | Accès officiel aux données Copernicus. | Données Sentinel officielles, téléchargement. | Gratuit |
| [Google Earth Engine](https://earthengine.google.com) | Plateforme d'analyse géospatiale à grande échelle. | Calcul sur de grands catalogues d'imagerie. | Gratuit non commercial, payant |
| [Felt](https://felt.com) | Cartes collaboratives en ligne. | Partage et annotation de cartes. | Gratuit limité, payant |
| [Mapbox](https://www.mapbox.com) | Plateforme de cartographie web. | Fonds de carte personnalisés, API. | Gratuit limité, payant |
| [ArcGIS Online](https://www.arcgis.com) | SIG en ligne d'Esri. | Large catalogue de couches, cartes narratives. | Gratuit limité, payant |
| [Natural Earth](https://www.naturalearthdata.com) | Données cartographiques mondiales libres. | Fonds de carte vectoriels et raster de domaine public. | Gratuit |
| [GADM](https://gadm.org) | Limites administratives mondiales. | Découpages par pays et subdivisions. | Gratuit non commercial |
| [Geofabrik](https://download.geofabrik.de) | Extraits régionaux d'OpenStreetMap. | Téléchargement par pays ou région. | Gratuit |
| [GeoNames](https://www.geonames.org) | Base de noms de lieux. | Recherche et géocodage de toponymes. | Gratuit |
| [Nominatim](https://nominatim.openstreetmap.org) | Géocodage OSM. | Passer d'une adresse à des coordonnées et inversement. | Gratuit, usage limité |
| [geojson.io](https://geojson.io) | Éditeur GeoJSON dans le navigateur. | Dessin et inspection rapide de géométries. | Gratuit |
| [Kepler.gl](https://kepler.gl) | Visualisation de grands jeux de données géospatiaux. | Cartes temporelles et densités. | Gratuit |
| [Peakvisor](https://peakvisor.com) | Identification de sommets sur panorama. | Aide à géolocaliser une photo de montagne. | Gratuit limité |
| [GeoGuessr-style trainers / Geotips](https://geotips.net) | Astuces de reconnaissance de pays (poteaux, plaques, routes). | Entraînement à la géolocalisation visuelle. | Gratuit |

## 3. Trafic aérien

Le suivi de vols repose surtout sur l'ADS-B, que certains appareils militaires ou d'État n'émettent pas ou masquent. Les plateformes non filtrées sont donc les plus utiles pour ces vols.

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [Flightradar24](https://www.flightradar24.com) | Suivi mondial de vols en temps réel. | Historique, interface grand public, couverture ADS-B et MLAT. | Gratuit limité, payant |
| [FlightAware](https://flightaware.com) | Suivi de vols et données aéronautiques. | Historique de vols, aviation générale, API. | Gratuit limité, payant |
| [ADS-B Exchange](https://www.adsbexchange.com) | Suivi de vols non filtré alimenté par des volontaires. | Affiche des appareils militaires et d'État souvent absents ailleurs. | Gratuit limité, payant |
| [RadarBox](https://www.radarbox.com) | Suivi de vols en temps réel. | Alternative à Flightradar24. | Gratuit limité, payant |
| [Planefinder](https://planefinder.net) | Suivi de vols en temps réel. | Interface simple, couverture mondiale. | Gratuit limité, payant |
| [OpenSky Network](https://opensky-network.org) | Réseau de capteurs ADS-B pour la recherche. | API ouverte, historique pour la recherche. | Gratuit pour la recherche |
| [Airframes.io](https://app.airframes.io) | Messages ACARS, VDL2 et HFDL. | Communications aéronautiques en direct. | Gratuit limité |
| [Aviation Safety Network](https://aviation-safety.net) | Base d'accidents et incidents. | Historique par appareil, compagnie, pays. | Gratuit |
| [JetPhotos](https://www.jetphotos.com) | Base de photos d'avions. | Identifier un appareil par son immatriculation. | Gratuit |
| [Planespotters](https://www.planespotters.net) | Base de flottes et d'immatriculations. | Historique d'un appareil (propriétaires, livrée). | Gratuit |
| [Aviation Edge](https://aviation-edge.com) | API de données aéronautiques. | Données de vols et d'aéroports. | Payant |
| [FAA Registry](https://registry.faa.gov) | Registre américain des aéronefs. | Identifier le propriétaire d'un appareil immatriculé N. | Gratuit |
| [Eurocontrol](https://www.eurocontrol.int) | Données de trafic aérien européen. | Statistiques et situation du réseau. | Gratuit |
| [LiveATC](https://www.liveatc.net) | Flux audio de communications ATC. | Écoute de la radio du contrôle aérien. | Gratuit |

## 4. Trafic maritime

Le suivi des navires repose sur l'AIS, que les navires peuvent couper ou falsifier. Pour détecter les navires qui « disparaissent », croisez l'AIS avec l'imagerie radar ou optique.

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [MarineTraffic](https://www.marinetraffic.com) | Suivi de navires en temps réel. | Grande couverture, fiches navires, ports. | Gratuit limité, payant |
| [VesselFinder](https://www.vesselfinder.com) | Suivi de navires en temps réel. | Alternative à MarineTraffic, historique de positions. | Gratuit limité, payant |
| [FleetMon](https://www.fleetmon.com) | Suivi de navires et de flottes. | Données de flottes. | À vérifier |
| [Global Fishing Watch](https://globalfishingwatch.org) | Suivi mondial de la pêche et de l'activité maritime. | Détection de comportements suspects, « éclipses » AIS, présence de flottes. | Gratuit |
| [Skylight (Vulcan)](https://www.skylight.global) | Plateforme de surveillance maritime. | Détection d'activités illégales, flotte fantôme. | Gratuit pour les autorités |
| [Windward](https://windward.ai) | Renseignement maritime. | Analyse de risque de navires, contournement de sanctions. | Payant |
| [Spire Maritime](https://spire.com) | Données AIS satellitaires. | Couverture hors port et haute mer. | Payant |
| [Equasis](https://www.equasis.org) | Base d'informations sur les navires. | Propriétaires, exploitants, inspections, pavillon. | Gratuit, inscription |
| [Paris MoU](https://www.parismou.org) | Contrôle par l'État du port. | Historique des inspections et détentions. | Gratuit |
| [IMO GISIS](https://gisis.imo.org) | Base de l'Organisation maritime internationale. | Numéros OMI, données de navires et d'incidents. | Gratuit, inscription |
| [OpenSeaMap](https://www.openseamap.org) | Carte nautique libre. | Aides à la navigation, ports. | Gratuit |
| [AISHub](https://www.aishub.net) | Échange de données AIS entre contributeurs. | Données AIS partagées. | Gratuit pour contributeurs |
| [Datalastic](https://datalastic.com) | API de données maritimes. | Positions et fiches de navires. | Payant |
| [ShipSpotting](https://www.shipspotting.com) | Photos de navires. | Identifier un navire par numéro OMI. | Gratuit |
| [Marine Regions](https://www.marineregions.org) | Limites maritimes (ZEE, eaux territoriales). | Référentiel des zones maritimes. | Gratuit |
| [Sentinel-1 (EO Browser)](https://apps.sentinel-hub.com/eo-browser/) | Imagerie radar SAR. | Détecter des navires même sans AIS et par temps couvert. | Gratuit |

## 5. Satellites : imagerie, suivi orbital et feux

| Outil | Catégorie | Description | Accès |
| --- | --- | --- | --- |
| [Sentinel Hub EO Browser](https://apps.sentinel-hub.com/eo-browser/) | Imagerie | Sentinel-1, 2, 3, Landsat et plus. Résolution de 10 m pour Sentinel-2, historique et comparaison de dates. | Gratuit limité, payant |
| [Copernicus Browser](https://browser.dataspace.copernicus.eu) | Imagerie | Accès officiel aux données Copernicus (UE). | Gratuit |
| [NASA Worldview](https://worldview.earthdata.nasa.gov) | Imagerie | Imagerie quotidienne quasi temps réel (MODIS, VIIRS), couches de feux et d'aérosols. | Gratuit |
| [USGS EarthExplorer](https://earthexplorer.usgs.gov) | Imagerie | Archives Landsat et autres jeux de données. | Gratuit |
| [Planet Explorer](https://www.planet.com/explorer/) | Imagerie | Imagerie quotidienne à haute fréquence (PlanetScope, SkySat). | Payant, programme de recherche |
| [Maxar / Vantor](https://www.maxar.com) | Imagerie | Imagerie très haute résolution, utilisée par les médias. | Payant |
| [Airbus OneAtlas](https://oneatlas.airbus.com) | Imagerie | Imagerie optique et radar commerciale (Pléiades, SPOT). | Payant |
| [Capella Space](https://www.capellaspace.com) | Radar SAR | Imagerie radar à haute résolution. | Payant |
| [ICEYE](https://www.iceye.com) | Radar SAR | Imagerie radar quotidienne, observation par tous temps. | Payant |
| [Umbra](https://umbra.space) | Radar SAR | Imagerie radar très haute résolution, données ouvertes échantillons. | Gratuit limité, payant |
| [Zoom Earth](https://zoom.earth) | Imagerie | Images satellites quasi temps réel, ouragans et feux. | Gratuit |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov) | Feux | Points de chaleur actifs (MODIS, VIIRS) quasi temps réel. Utile aussi pour repérer incendies liés à des frappes. | Gratuit |
| [Sentinel Playground](https://www.sentinel-hub.com/explore/sentinel-playground/) | Imagerie | Visualisation rapide de Sentinel. | Gratuit |
| [N2YO](https://www.n2yo.com) | Suivi orbital | Suivi de satellites en temps réel, passages au-dessus d'un lieu. | Gratuit |
| [Heavens-Above](https://www.heavens-above.com) | Suivi orbital | Passages de satellites, ISS, Starlink. | Gratuit |
| [Space-Track](https://www.space-track.org) | Suivi orbital | Données orbitales officielles (TLE) du US Space Force. | Gratuit, inscription |
| [CelesTrak](https://celestrak.org) | Suivi orbital | Données TLE et catalogues de satellites. | Gratuit |
| [In-The-Sky](https://in-the-sky.org) | Astronomie | Calendrier astronomique et passages visibles. | Gratuit |
| [Orbitron](http://www.stoff.pl) | Suivi orbital | Logiciel de suivi de satellites (Windows). | Gratuit |
| [SatNOGS](https://satnogs.org) | Radio | Réseau open source de stations d'écoute de satellites. | Gratuit |
| [Gpredict](https://github.com/csete/gpredict) | Suivi orbital | Logiciel libre de suivi de satellites en temps réel. | Gratuit |
| [Satellite Map Space](https://satellitemap.space) | Suivi orbital | Carte des satellites (Starlink, etc.). | Gratuit |

## 6. Météo et climat

La météo sert en OSINT à dater ou vérifier une image (nuages, pluie, vent) et à évaluer les conditions d'une opération.

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [Windy](https://www.windy.com) | Cartes météo interactives (vent, pluie, vagues, nuages). | Plusieurs modèles (ECMWF, GFS, ICON), vue radar et satellite. | Gratuit |
| [Meteoblue](https://www.meteoblue.com) | Prévisions et archives météo. | Données historiques pour dater une scène. | Gratuit limité, payant |
| [Ventusky](https://www.ventusky.com) | Cartes météo visuelles. | Interface simple, température, vent, pression. | Gratuit |
| [Open-Meteo](https://open-meteo.com) | API météo ouverte. | Données historiques depuis 1940, sans clé. | Gratuit non commercial |
| [Meteostat](https://meteostat.net) | Données météo historiques par station. | Relevés passés pour vérifier une date. | Gratuit |
| [Wunderground](https://www.wunderground.com) | Réseau de stations météo personnelles. | Relevés locaux très fins. | Gratuit |
| [Weather Underground History](https://www.wunderground.com/history) | Historique d'observations par station. | Vérifier le temps à un lieu et une heure. | Gratuit |
| [NOAA / National Weather Service](https://www.weather.gov) | Prévisions et alertes américaines. | Données officielles, API ouverte. | Gratuit |
| [Météo-France](https://meteofrance.com) | Service météo français. | Vigilance météo, données publiques. | Gratuit |
| [ECMWF](https://www.ecmwf.int) | Centre européen de prévisions à moyen terme. | Référence pour les modèles, réanalyses ERA5. | Gratuit limité |
| [Copernicus Climate Data Store](https://cds.climate.copernicus.eu) | Données climatiques et réanalyses. | ERA5 et jeux de données climatiques. | Gratuit |
| [Climate Reanalyzer](https://climatereanalyzer.org) | Cartes et séries climatiques. | Visualisation de températures et de glaces. | Gratuit |
| [Lightning Maps](https://www.lightningmaps.org) | Carte d'impacts de foudre en temps réel. | Repérer un orage à un instant donné. | Gratuit |
| [Blitzortung](https://www.blitzortung.org) | Réseau collaboratif de détection de foudre. | Données de foudre en temps réel. | Gratuit |
| [Tropical Tidbits](https://www.tropicaltidbits.com) | Analyse de cyclones tropicaux. | Cartes et modèles. | Gratuit |
| [NOAA National Hurricane Center](https://www.nhc.noaa.gov) | Suivi officiel des cyclones atlantiques et du Pacifique est. | Avis et trajectoires. | Gratuit |
| [Earth Nullschool](https://earth.nullschool.net) | Visualisation de vents et courants globaux. | Rendu global en temps réel. | Gratuit |

## 7. Conflits

Les cartes de conflit agrègent des sources hétérogènes et parfois partisanes. Lisez la méthodologie de chaque projet et recoupez avec des données de base.

| Outil | Description | Points forts | Accès |
| --- | --- | --- | --- |
| [ACLED](https://acleddata.com) | Base de données d'événements de violence politique et de manifestations. | Données codées par événement, tableau de bord, API. | Gratuit non commercial, inscription |
| [UCDP](https://ucdp.uu.se) | Programme de données sur les conflits d'Uppsala. | Jeux de données académiques de référence sur les conflits armés. | Gratuit |
| [GDELT](https://www.gdeltproject.org) | Base mondiale d'événements déduits de la presse. | Très grand volume, requêtes BigQuery, analyse de tendances médiatiques. | Gratuit |
| [Liveuamap](https://liveuamap.com) | Carte d'événements de conflit en temps réel. | Agrégation de sources ouvertes, couverture régionale. | Gratuit limité, payant |
| [ISW (Institute for the Study of War)](https://understandingwar.org) | Analyses et cartes de situation. | Cartes quotidiennes, notamment sur l'Ukraine. | Gratuit |
| [DeepStateMap](https://deepstatemap.live) | Carte de la ligne de front en Ukraine. | Mise à jour de la ligne de contrôle. | Gratuit |
| [Oryx](https://www.oryxspioenkop.com) | Décompte de pertes d'équipements documentées par photo. | Méthode fondée sur des preuves visuelles. | Gratuit |
| [Bellingcat](https://www.bellingcat.com) | Enquêtes OSINT et guides méthodologiques. | Référence en vérification et géolocalisation. | Gratuit |
| [Airwars](https://airwars.org) | Suivi des frappes aériennes et des victimes civiles. | Base documentée par incident. | Gratuit |
| [Syrian Archive / Mnemonic](https://mnemonic.org) | Archivage de preuves vidéo de violations. | Conservation et vérification de contenus. | Gratuit |
| [Conflict Observatory (Yale HRL)](https://hub.conflictobservatory.org) | Rapports sur l'imagerie des conflits. | Analyses d'imagerie sur des zones de conflit. | Gratuit |
| [SIPRI](https://www.sipri.org) | Institut de recherche sur la paix. | Bases de données sur les dépenses militaires et transferts d'armes. | Gratuit |
| [Global Terrorism Database](https://www.start.umd.edu/gtd/) | Base de données d'attentats depuis 1970. | Données historiques par incident. | Gratuit, inscription |
| [Small Arms Survey](https://www.smallarmssurvey.org) | Recherche sur les armes légères. | Rapports et données. | Gratuit |

## 8. Catastrophes

| Outil | Catégorie | Description | Accès |
| --- | --- | --- | --- |
| [USGS Earthquakes](https://earthquake.usgs.gov/earthquakes/map/) | Séismes | Carte et flux de séismes mondiaux en temps quasi réel. | Gratuit |
| [EMSC / CSEM](https://www.emsc-csem.org) | Séismes | Centre séismologique euro-méditerranéen, informations rapides, témoignages. | Gratuit |
| [GDACS](https://www.gdacs.org) | Alertes multi-aléas | Alertes mondiales (séismes, cyclones, inondations, volcans) par l'ONU et l'UE. | Gratuit |
| [ReliefWeb](https://reliefweb.int) | Humanitaire | Rapports et cartes de l'ONU OCHA sur les crises. | Gratuit |
| [Humanitarian Data Exchange (HDX)](https://data.humdata.org) | Humanitaire | Jeux de données humanitaires ouverts. | Gratuit |
| [Copernicus EMS](https://emergency.copernicus.eu) | Cartographie de crise | Cartographie rapide par satellite lors de catastrophes. | Gratuit |
| [EFFIS](https://effis.jrc.ec.europa.eu) | Feux de forêt | Système européen d'information sur les feux de forêt. | Gratuit |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov) | Feux | Points de chaleur actifs quasi temps réel. | Gratuit |
| [Global Flood Awareness System (GloFAS)](https://global-flood.emergency.copernicus.eu) | Inondations | Prévision mondiale des crues. | Gratuit |
| [Dartmouth Flood Observatory](https://floodobservatory.colorado.edu) | Inondations | Archive mondiale d'inondations. | Gratuit |
| [Smithsonian Global Volcanism Program](https://volcano.si.edu) | Volcans | Activité volcanique mondiale hebdomadaire. | Gratuit |
| [Tsunami.gov (NOAA)](https://www.tsunami.gov) | Tsunamis | Alertes officielles de tsunami. | Gratuit |
| [Pacific Disaster Center](https://www.pdc.org) | Multi-aléas | Suivi et analyse des risques. | Gratuit, certains services payants |
| [Red Cross / Red Crescent (IFRC GO)](https://go.ifrc.org) | Humanitaire | Plateforme d'opérations de la Fédération internationale. | Gratuit |
| [Ushahidi](https://www.ushahidi.com) | Crowdsourcing | Plateforme de signalement collaboratif de crises. | Gratuit limité, payant |
| [OCHA FTS](https://fts.unocha.org) | Humanitaire | Suivi des financements humanitaires. | Gratuit |
| [Our World in Data](https://ourworldindata.org) | Données | Historique de catastrophes et statistiques mondiales. | Gratuit |
| [EM-DAT](https://www.emdat.be) | Base de données | Base internationale de catastrophes. | Gratuit, inscription |
| [Sentinel Asia](https://sentinel-asia.org) | Cartographie de crise | Support d'urgence par imagerie pour l'Asie. | Gratuit |
| [Information Hub for Disaster Risk (PreventionWeb)](https://www.preventionweb.net) | Analyse | Ressources sur la réduction des risques. | Gratuit |

## 9. Géopolitique

| Outil | Catégorie | Description | Accès |
| --- | --- | --- | --- |
| [Crisis Group](https://www.crisisgroup.org) | Think tank | Analyses de conflits et CrisisWatch mensuel. | Gratuit |
| [CSIS](https://www.csis.org) | Think tank | Recherche stratégique et sécurité, bases de données. | Gratuit |
| [Chatham House](https://www.chathamhouse.org) | Think tank | Analyses internationales. | Gratuit, certains contenus payants |
| [IFRI](https://www.ifri.org) | Think tank | Institut français des relations internationales. | Gratuit |
| [IRIS](https://www.iris-france.org) | Think tank | Institut de relations internationales et stratégiques. | Gratuit |
| [Carnegie Endowment](https://carnegieendowment.org) | Think tank | Recherche en politique étrangère. | Gratuit |
| [IISS](https://www.iiss.org) | Think tank | Institut international d'études stratégiques, Military Balance. | Payant, certains contenus gratuits |
| [SIPRI](https://www.sipri.org) | Données | Dépenses militaires, transferts d'armes, armes nucléaires. | Gratuit |
| [World Bank Open Data](https://data.worldbank.org) | Données | Indicateurs économiques et sociaux par pays. | Gratuit |
| [IMF Data](https://data.imf.org) | Données | Données économiques et financières. | Gratuit |
| [UN Data / UN Comtrade](https://comtrade.un.org) | Données | Statistiques de commerce international. | Gratuit, API limitée |
| [Freedom House](https://freedomhouse.org) | Indices | Indices de liberté par pays. | Gratuit |
| [V-Dem](https://www.v-dem.net) | Indices | Données sur la démocratie. | Gratuit |
| [Global Peace Index](https://www.visionofhumanity.org) | Indices | Classement de paix par pays. | Gratuit |
| [Fragile States Index](https://fragilestatesindex.org) | Indices | Indice de fragilité des États. | Gratuit |
| [Reporters sans frontières](https://rsf.org) | Indices | Classement de la liberté de la presse. | Gratuit |
| [OFAC Sanctions List Search](https://sanctionssearch.ofac.treas.gov) | Sanctions | Listes de sanctions américaines. | Gratuit |
| [EU Sanctions Map](https://www.sanctionsmap.eu) | Sanctions | Carte des sanctions de l'UE. | Gratuit |
| [OpenSanctions](https://www.opensanctions.org) | Sanctions | Base ouverte de sanctions et de personnes politiquement exposées. | Gratuit non commercial, payant |
| [OCCRP Aleph](https://aleph.occrp.org) | Enquête | Archive de documents et registres de sociétés. | Gratuit, inscription |
| [OpenCorporates](https://opencorporates.com) | Entreprises | Registre ouvert d'entreprises. | Gratuit limité, payant |
| [ICIJ Offshore Leaks](https://offshoreleaks.icij.org) | Enquête | Base d'entités offshore issues des enquêtes ICIJ. | Gratuit |
| [Council on Foreign Relations](https://www.cfr.org) | Think tank | Analyses de politique étrangère et Global Conflict Tracker. | Gratuit |
| [Natural Resource Governance Institute](https://resourcegovernance.org) | Données | Gouvernance des ressources naturelles. | Gratuit |
| [Wikipedia / Wikidata](https://www.wikidata.org) | Données | Faits structurés sur personnes, organisations et lieux. | Gratuit |

## 10. Projets open source

| Projet | Thème | Description |
| --- | --- | --- |
| [QGIS](https://qgis.org) | SIG | SIG de bureau complet. |
| [GDAL](https://gdal.org) | SIG | Bibliothèque et outils de conversion de données raster et vecteur. |
| [GeoPandas](https://geopandas.org) | SIG | Analyse de données géospatiales en Python. |
| [Rasterio](https://rasterio.readthedocs.io) | SIG | Lecture et écriture de données raster en Python. |
| [OSMnx](https://github.com/gboeing/osmnx) | SIG | Réseaux routiers et bâtiments OSM en Python. |
| [Leaflet](https://leafletjs.com) | Web | Bibliothèque JavaScript de cartes interactives. |
| [MapLibre GL](https://maplibre.org) | Web | Cartes vectorielles web libres. |
| [Kepler.gl](https://github.com/keplergl/kepler.gl) | Visualisation | Visualisation de grands jeux de données géospatiaux. |
| [Sentinelsat / CDSETool](https://github.com/sentinelsat/sentinelsat) | Satellites | Recherche et téléchargement de données Sentinel par script. |
| [Satpy](https://github.com/pytroll/satpy) | Satellites | Lecture et traitement de données satellite météo et d'observation. |
| [Orekit](https://www.orekit.org) | Orbites | Bibliothèque de dynamique orbitale. |
| [Skyfield](https://rhodesmill.org/skyfield/) | Orbites | Calcul de positions de satellites et d'astres en Python. |
| [SatNOGS](https://satnogs.org) | Radio | Réseau libre de stations de réception de satellites. |
| [tar1090 / readsb](https://github.com/wiedehopf/tar1090) | Aérien | Interface web et décodeur ADS-B pour son propre récepteur. |
| [dump1090](https://github.com/flightaware/dump1090) | Aérien | Décodeur ADS-B pour clé SDR. |
| [OpenSky API / pyopensky](https://github.com/open-aviation/pyopensky) | Aérien | Accès Python aux données de vol ouvertes. |
| [AIS-catcher](https://github.com/jvde-github/AIS-catcher) | Maritime | Récepteur AIS pour clé SDR. |
| [OpenCPN](https://opencpn.org) | Maritime | Logiciel de navigation nautique libre. |
| [Exiftool](https://exiftool.org) | IMINT | Lecture de métadonnées de photos et vidéos. |
| [ArchiveBox](https://archivebox.io) | Archivage | Archivage local de pages web pour preuves. |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Médias | Téléchargement de vidéos depuis de nombreux sites. |
| [ffmpeg](https://ffmpeg.org) | Médias | Extraction d'images et conversion de vidéos. |
| [Maigret / Sherlock](https://github.com/soxoj/maigret) | Identités | Recherche de comptes par pseudonyme. |
| [Spiderfoot](https://github.com/smicallef/spiderfoot) | Framework | Automatisation de collecte OSINT. |
| [Open Source Intelligence Framework](https://osintframework.com) | Référentiel | Arborescence de liens par thème. |

## Conseils d'usage

- **Vérifier une image** : recherche inversée (Google, Yandex, Bing, TinEye), métadonnées, puis géolocalisation (relief, bâtiments, ombres) et datation (météo, soleil).
- **Confirmer un événement** : croisez une source visuelle, une source satellite (FIRMS, Sentinel) et un témoignage défini dans le temps.
- **Vols et navires cachés** : ADS-B Exchange pour l'aérien, Sentinel-1 et Global Fishing Watch pour le maritime.
- **Conserver ses preuves** : archivez les pages et les médias avant analyse, car les contenus disparaissent vite.

## Note d'usage

Cette liste est rédigée de mémoire, sans vérification en ligne à la date du 2026-12-11. Les noms de domaine, offres gratuites, prix et modèles d'accès changent souvent, et certains services peuvent avoir disparu ou été renommés : vérifiez avant de vous y appuyer. Les données de conflit viennent de sources parfois partisanes ; recoupez toujours. Respectez la législation sur les données personnelles, notamment pour la reconnaissance faciale.
