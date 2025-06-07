# Estructura del proyecto

## Front-end

frontend/
├── public/                    # Recursos estáticos
│   └── _redirects            # Reglas de redirección de Netlify para SPA
├── src/
│   ├── components/           # Componentes reutilizables de React
│   │   ├── Carousel.jsx      
│   │   ├── CarouselItem.jsx  
│   │   ├── Footer.jsx        
│   │   ├── Hero.jsx         
│   │   ├── Layout.jsx        
│   │   ├── Navbar.jsx        
│   │   └── ...
│   ├── config/               # Archivos de configuración
│   │   └── env.js          
│   ├── context/              # Gestión del estado de autenticación
│   │   └── AuthContext.jsx 
│   ├── css/                  # Hojas de estilo CSS
│   │   ├── index2.css      
│   │   ├── auth.css         
│   │   ├── media-detail.css 
│   │   ├── profile.css 
│   │   └── ...
│   ├── pages/                # Páginas principales
│   │   ├── Home.jsx         
│   │   ├── Movies.jsx       
│   │   ├── MovieDetail.jsx  
│   │   ├── Series.jsx 
│   │   ├── SeriesDetail.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   └── Profile.jsx
│   ├── services/             # Servicio de API
│   │   ├── authServices.js
│   │   ├── listServices.js 
│   │   ├── moviesServices.js 
│   │   ├── seriesServices.js 
│   │   └── userServices.js  
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css  
└── package.json            # Dependencias y scripts de construcción

## Back-end

backend/
├── .env.example           
├── .htaccess              
├── README.md              
├── index.php             
├── api/                   # Endpoints de API organizados por funcionalidad
│   ├── auth/              # Endpoints de autenticación
│   │   ├── login.php     
│   │   ├── logout.php     
│   │   ├── register.php   
│   │   ├── session.php   
│   │   └── update-profile.php 
│   ├── lists/             # Gestión de listas de usuario
│   │   ├── add.php       
│   │   ├── check.php     
│   │   ├── get-data.php   
│   │   ├── get.php      
│   │   ├── remove.php     
│   │   └── update-data.php 
│   ├── movies/            # Endpoints de datos de películas
│   │   ├── detail.php    
│   │   ├── index.php     
│   │   ├── search.php   
│   │   └── top.php     
│   └── series/            # Endpoints de datos de series de TV
│       ├── detail.php     
│       ├── index.php      
│       ├── search.php    
│       └── top.php        
├── config/                # Configuración
│   └── config.php        
└── includes/              # Clases compartidas y utilidades
    ├── ApiHelper.php      
    ├── Database.php      
    ├── ListManager.php    
    ├── TMDBService.php    
    └── User.php           