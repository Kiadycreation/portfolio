<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Ta'Loc - Location d'Outils, Matériel & Projets près de chez vous</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body{font-family:'Segoe UI',Arial,sans-serif; margin:0; background:#f8fafd; color:#18282f;}
    header{display:flex;justify-content:space-between;align-items:center;background:#fff;padding:15px 5vw 13px 5vw;border-bottom:1px solid #dde4ee;z-index:2;}
    header img{height:44px;}
    header .login-btn{color:#e13b34;font-weight:600;padding:7px 18px;text-decoration:none;border:1.4px solid #e13b34;border-radius:7px;transition:.2s;}
    header .login-btn:hover{background:#e13b34;color:#fff;}
    .side-nav{position:fixed;right:0;top:75px;z-index:12;background:#eafdfe;border-radius:15px 0 0 15px;box-shadow:0 3px 18px #bfcde931;padding:15px 18px 5px 22px;display:flex;flex-direction:column;align-items:flex-end;gap:13px;}
    .side-nav a{color:#1166bb;text-decoration:none;font-weight:600;font-size:1.02em;transition:.14s;}
    .side-nav a:hover{color:#e13b34;}
    @media (max-width:1100px){ .side-nav{display:none;} }
    @media (max-width:600px){
      header{padding:11px 2vw;}
      .home-hero h1{font-size:1.55em;}
    }
    .home-hero{
      display:flex;align-items:center;justify-content:space-between;
      max-width:1100px;margin:45px auto 16px;padding:0 9vw;}
    .home-hero .hero-text{flex:1;}
    .home-hero h1{font-size:2.7em;color:#e13b34;margin:.15em 0 .35em;}
    .home-hero p{font-size:1.27em;margin-bottom:17px;}
    .cta-primary{background:#19bd56;color:#fff;border:none;padding:13px 33px;border-radius:8px;font-weight:700;box-shadow:0 7px 28px #0ec21d22;font-size:1.16em;transition:.18s;}
    .cta-primary:hover{background:#0e7e39;}
    .home-hero .hero-img{flex:1.1;display:flex;justify-content:flex-end;}
    .home-hero img{width:390px;max-width:92vw;border-radius:23px;box-shadow:0 19px 45px #a2d3e326;}
    .search-block{margin:10px 0 42px 0;max-width:1050px;background:#fff;border-radius:12px;padding:24px 26px 4px 26px;box-shadow:0 6px 28px #bcd0e934;}
    .searchbar-row{display:flex;gap:13px;}
    .searchbar-row input,.searchbar-row select{padding:13px 15px;font-size:1.06em;border-radius:8px;border:1px solid #bbc9e6;background:#f6f6fd;}
    .searchbar-row button{background:#e13b34;color:#fff;border:none;border-radius:8px;font-weight:600;padding:13px 28px;cursor:pointer;font-size:1.1em;}
    .gallery-block{margin:auto;max-width:1120px;}
    .tabs{display:flex;gap:33px;margin:0 2vw 23px;flex-wrap:wrap;}
    .tab-btn{background:none;color:#1166bb;font-weight:600;border:none;font-size:1.16em;padding:7px 22px 7px 5px;border-radius:9px;cursor:pointer;transition:.13s;}
    .tab-btn:hover,.tab-btn.active{color:#e13b34;background:#f7e5eb;}
    .locations-gallery{
      display:flex;flex-wrap:wrap;gap:26px;justify-content:center;}
    .card{
      background:#fff;border-radius:13px;box-shadow:0 4px 17px #c1cee933;
      width:256px;display:flex;flex-direction:column;margin-bottom:15px;}
    .card .top-bar{display:flex;justify-content:space-between;align-items:center;font-size:.96em;padding:8px 15px 0;}
    .card .user-badge{color:#276789;}
    .fav-btn{background:none;border:none;cursor:pointer;font-size:1.3em;color:#e13b34;}
    .card img{width:100%;height:155px;object-fit:cover;border-radius:10px;margin-top:7px;}
    .card-body{padding:13px 15px 10px;display:flex;flex-direction:column;}
    .card-title{font-weight:700;color:#202b55;font-size:1.1em;margin-bottom:5px;}
    .card-meta{font-size:.94em;color:#8297c4;margin-bottom:3px;}
    .card-price{font-weight:700;color:#e13b34;margin-left:auto;font-size:1em;}
    .card-footer{font-size:.91em;color:#8b9aaa;padding:0 15px 8px;}
    /* Rubrique témoignages */
    .testimonials{background:#f6fafb;padding:32px 0;}
    .testimonials-block{max-width:1080px;margin:0 auto;display:flex;gap:32px;flex-wrap:wrap;}
    .testimonial{background:#fff;box-shadow:0 2px 19px #bcd0e941;border-radius:11px;padding:19px 21px;flex:1 1 260px;min-width:240px;}
    .testimonial span{color:#e13b34;font-size:1.16em;margin-right:.5em;}
    .testimonial p{font-size:1.07em;}
    /* FAQ */
    .faq-block{max-width:920px;margin:28px auto;background:#fff;padding:32px 28px;border-radius:13px;box-shadow:0 4px 19px #bcd0e912;}
    .faq-block h2{color:#1166bb;font-size:1.22em;}
    .faq-list{padding:0;list-style:none;}
    .faq-list li{margin-bottom:11px;}
    .faq-q{font-weight:600;color:#214784;}
    .faq-a{color:#3b4d68;margin-left:6px;}
    /* Blog/astuces */
    .blog-block{background:#f8fafd;border-radius:0;max-width:1080px;margin:0 auto 38px;}
    .blog-block h2{color:#e13b34;margin:32px 0 19px;}
    .blog-list{display:flex;flex-wrap:wrap;gap:25px;}
    .blog-entry{background:#fff;border-radius:10px;padding:17px 19px;flex:1 1 250px;box-shadow:0 2px 18px #bfdcf035;min-width:240px;}
    .blog-entry-title{font-weight:700;font-size:1.03em;color:#1654b1;}
    .about-section{background:#fff;border-radius:13px;max-width:980px;margin:41px auto;box-shadow:0 7px 27px #aeb6c719;padding:36px 30px;}
    .about-section h2{color:#1166bb;font-size:1.25em;}
    .about-section p{color:#1c2c47;font-size:1.09em;line-height:1.6;}
    /* Contact */
    .contact-block{background:#fff;border-radius:13px;max-width:680px;margin:42px auto 44px;box-shadow:0 4px 23px #bbcfd125;padding:27px;}
    .contact-block h2{margin-bottom:13px;color:#e13b34;}
    .contact-block label{display:block;margin-bottom:3px;font-weight:600;color:#155a94;} .contact-block input,.contact-block textarea{width:100%;margin-bottom:13px;padding:9px;border:1px solid #bad4ef;border-radius:6px;}
    .contact-block button{background:#19bd56;color:#fff;font-weight:600;border:none;padding:11px 21px;border-radius:7px;}
    @media (max-width:1090px){.home-hero,.gallery-block{padding-left:3vw;padding-right:3vw;}}
    @media (max-width:810px){.home-hero{flex-direction:column-reverse;gap:18px;} .home-hero img{width:99vw;max-width:370px;} .tabs{gap:3vw;}}
    @media (max-width:600px){.tabs{flex-direction:column;} .blog-block,.testimonials-block{flex-direction:column;gap:13px;}}
    /* Login popup */
    .login-popup-bg { display:none; position:fixed; top:0;left:0;right:0;bottom:0; background:rgba(36,52,105,0.07); z-index:40; }
    .login-popup { display:block; position:fixed; min-width:310px; left:50%; top:50%; transform:translate(-50%,-50%); background:#fff; padding:36px 35px 26px 35px; border-radius:13px; box-shadow:0 0 40px #a4adca41; z-index:45;}
    .login-popup h2 { color:#1455a9; margin:0 0 12px 0; }
    .login-popup input { width:100%; margin-bottom:15px; padding:10px; font-size:1em; border:1px solid #c3d1ed; border-radius:7px;}
    .login-popup button { color:#fff; background:#e13b34; border:none; padding:11px 33px; border-radius:7px; font-weight:600; font-size:1em; margin-top:5px; cursor:pointer; }
    .close-btn { position:absolute; top:8px; right:21px; color:#111; font-size:1.2em; background:none; border:none; cursor:pointer;}
  </style>
</head>
<body>
<header>
  <img src="https://ta-loc.fr/static/media/logo.3849600a0fc4e628f927.png" alt="TaLoc logo">
  <a href="#" class="login-btn" onclick="openLogin(event)">Se connecter</a>
</header>

<nav class="side-nav">
  <a href="#searchloc">Trouver un outil</a>
  <a href="#decouvrir">Nos locations</a>
  <a href="#cat">Catégories</a>
  <a href="#avis">Témoignages</a>
  <a href="#astuces">Astuces</a>
  <a href="#faq">FAQ</a>
  <a href="#aboutus">À propos</a>
  <a href="#contactus">Contact</a>
  <a href="#" onclick="openLogin(event)">Se connecter</a>
</nav>

<section class="home-hero">
  <div class="hero-text">
    <h1>Louer partout, facilement et localement</h1>
    <p>
      Découvrez des outils, du matériel et des services à louer, proposés par vos voisins et professionnels près de chez vous. 
      Économisez, partagez, agissez pour une consommation plus responsable.
    </p>
    <button class="cta-primary" onclick="window.location.href='#decouvrir'">Découvrir les locations</button>
  </div>
  <div class="hero-img">
    <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=facearea&w=400&q=80" alt="outils à louer TaLoc">
  </div>
</section>

<div class="search-block" id="searchloc">
  <form class="searchbar-row" onsubmit="event.preventDefault(); showLocations();">
    <input type="text" id="keyword" placeholder="Rechercher un outil (ex: perceuse, tondeuse)">
    <input type="text" id="location" placeholder="Lieu (ex: Limoges, Paris)">
    <select id="cat">
      <option value="">Toutes catégories</option>
      <option>Bricolage</option>
      <option>Jardinage</option>
      <option>Mobilier</option>
      <option>Événementiel</option>
      <option>Electroménager</option>
      <option>Transport</option>
    </select>
    <button type="submit">Chercher</button>
  </form>
</div>

<div class="gallery-block">
  <div class="tabs" id="decouvrir">
    <button class="tab-btn active" onclick="switchCat('all',event)">Toutes</button>
    <button class="tab-btn" onclick="switchCat('Bricolage',event)">Bricolage</button>
    <button class="tab-btn" onclick="switchCat('Jardinage',event)">Jardinage</button>
    <button class="tab-btn" onclick="switchCat('Événementiel',event)">Événementiel</button>
    <button class="tab-btn" onclick="switchCat('Transport',event)">Transport</button>
    <button class="tab-btn" onclick="switchCat('Electroménager',event)">Electroménager</button>
  </div>
  <div class="locations-gallery" id="gallery"></div>
</div>

<section class="testimonials" id="avis">
  <h2 class="section-title">Témoignages</h2>
  <div class="testimonials-block">
    <div class="testimonial"><span>⭐⭐⭐⭐⭐</span><p>Location rapide et matériel impeccable. J’ai pu finir mes travaux sans investir ! – Samuel D., Limoges</p></div>
    <div class="testimonial"><span>⭐⭐⭐⭐⭐</span><p>Super facile de réserver : j’ai trouvé une tondeuse à deux rues de chez moi ! – Jade, Paris</p></div>
    <div class="testimonial"><span>⭐⭐⭐⭐⭐</span><p>Le service clients est top, ils m’ont conseillé pour trouver la bonne échelle – Ahmed, Poitiers</p></div>
  </div>
</section>

<section class="blog-block" id="astuces">
  <h2>Astuces & Blog</h2>
  <div class="blog-list">
    <div class="blog-entry">
      <div class="blog-entry-title">Bien choisir son outil pour un projet</div>
      <div>Nos experts vous expliquent comment sélectionner le bon outil selon vos travaux.</div>
    </div>
    <div class="blog-entry">
      <div class="blog-entry-title">Pourquoi louer plutôt qu’acheter ?</div>
      <div>Découvrez tous les avantages économiques et écologiques de la location de proximité.</div>
    </div>
    <div class="blog-entry">
      <div class="blog-entry-title">5 gestes pour une location réussie</div>
      <div>Les clés pour louer, rendre et communiquer facilement avec le propriétaire.</div>
    </div>
  </div>
</section>

<section class="faq-block" id="faq">
  <h2>FAQ</h2>
  <ul class="faq-list">
    <li><span class="faq-q">Comment réserver un outil ?</span>
        <span class="faq-a">Recherchez, cliquez sur “Réserver”, puis confirmez les dates. Paiement en ligne sécurisé.</span></li>
    <li><span class="faq-q">Faut-il une caution ?</span>
        <span class="faq-a">Oui, selon le type d’outil, une caution peut être demandée lors de la réservation.</span></li>
    <li><span class="faq-q">Je peux contacter le loueur ?</span>
        <span class="faq-a">Une messagerie interne est intégrée pour échanger directement.</span></li>
  </ul>
</section>

<div class="about-section" id="aboutus">
  <h2>À propos de Ta'Loc</h2>
  <p>
    Plateforme collaborative : Ta'Loc met en relation des particuliers et professionnels souhaitant louer ou proposer leurs outils.
    – Large choix de produits actualisés <br>
    – Interface simple, rapide & sécurisée <br>
    – Support client réactif
  </p>
</div>

<section class="contact-block" id="contactus">
  <h2>Contact</h2>
  <form onsubmit="event.preventDefault();alert('Votre message a bien été envoyé !');this.reset();">
    <label>Nom</label>
    <input type="text" required>
    <label>Email</label>
    <input type="email" required>
    <label>Message</label>
    <textarea rows="3" required></textarea>
    <button type="submit">Envoyer</button>
  </form>
</section>

<!-- Connexion -->
<div class="login-popup-bg" id="loginWindow" style="display:none;" onclick="closeLogin(event)">
  <form class="login-popup" onclick="event.stopPropagation();">
    <button type="button" class="close-btn" onclick="closeLogin(event)">&#10005;</button>
    <h2>Se connecter</h2>
    <input type="email" placeholder="Email" required>
    <input type="password" placeholder="Mot de passe" required>
    <button type="submit">Connexion</button>
  </form>
</div>

<script>
const tools = [
  {user:"NostAllGeek", title:"Perceuse sans fil", img:"https://images.unsplash.com/photo-1432888498266-38ffec3eaf0a?auto=format&fit=facearea&w=360&q=80", meta:"Limoges", cat:"Bricolage", price:9, liked:false},
  {user:"EcoJardin", title:"Tondeuse Jardin 1200W", img:"https://images.unsplash.com/photo-1432888498266-38ffec3eaf0a?auto=format&fit=max&w=360&q=80", meta:"Paris", cat:"Jardinage", price:15, liked:false},
  {user:"LMTools", title:"Échelle télescopique 5m", img:"https://images.unsplash.com/photo-1520880867055-1e30d1cb001c?auto=format&fit=max&w=360&q=80", meta:"Limoges", cat:"Bricolage", price:11, liked:false},
  {user:"Abrifete IDF", title:"Tente nomade 80m2", img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=facearea&w=360&q=80", meta:"Poitiers", cat:"Événementiel", price:55, liked:false},
  {user:"ColinD", title:"Steamer", img:"https://images.unsplash.com/photo-1465101046530-73398c7f28ca?auto=format&fit=facearea&w=360&q=80", meta:"Brive-la-Gaillarde", cat:"Electroménager", price:12, liked:false},
  {user:"Alix", title:"Cliquet Autobest 1/4'", img:"https://images.unsplash.com/photo-1519121781953-4342f31c29c7?auto=format&fit=facearea&w=360&q=80", meta:"Limoges", cat:"Bricolage", price:8, liked:false},
  {user:"Alix", title:"Boîte Facom Nano", img:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=facearea&w=360&q=80", meta:"Poitiers", cat:"Bricolage", price:12, liked:false},
  {user:"ColinD", title:"Fer à repasser", img:"https://images.unsplash.com/photo-1519125323398-675f0ddb6308?auto=format&fit=facearea&w=360&q=80", meta:"Paris", cat:"Electroménager", price:6, liked:false},
  {user:"Alix", title:"Rouleau à Gazon", img:"https://images.unsplash.com/photo-1454023492550-5696f8ff10e1?auto=format&fit=facearea&w=360&q=80", meta:"Limoges", cat:"Jardinage", price:7, liked:false},
  {user:"P-Startup", title:"Remorque double essieu", img:"https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=facearea&w=360&q=80", meta:"Limoges", cat:"Transport", price:22, liked:false},
  {user:"Alix", title:"Débroussailleuse thermique", img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=facearea&w=360&q=80", meta:"Angoulême", cat:"Jardinage", price:16, liked:false},
  {user:"Festloc", title:"Pack sono 2000w", img:"https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=facearea&w=360&q=80", meta:"Paris", cat:"Événementiel", price:38, liked:false},
];

let actualCat = 'all';

function showLocations(){
  const kw = document.getElementById('keyword').value.trim().toLowerCase();
  const loc = document.getElementById('location').value.trim().toLowerCase();
  const cat = actualCat==='all'?'':actualCat;
  let filtered = tools.filter(t =>
    (kw==='' || t.title.toLowerCase().includes(kw)) &&
    (loc==='' || t.meta.toLowerCase().includes(loc)) &&
    (cat==='' || t.cat===cat)
  );
  render(filtered);
}

function switchCat(cat, e){
  actualCat = cat==='all'?'all':cat;
  document.querySelectorAll('.tab-btn').forEach(btn=>btn.classList.remove('active'));
  e.target.classList.add('active');
  showLocations();
}

function toggleLike(idx){
  tools[idx].liked=!tools[idx].liked;
  showLocations();
}
function render(list=tools){
  const gal=document.getElementById('gallery'); gal.innerHTML='';
  if(list.length===0) gal.innerHTML="<div style='color:#a33;font-size:1.1em;padding:32px;'>Aucun résultat pour cette recherche.</div>";
  list.forEach((t,idx)=>{
    gal.innerHTML+=`
    <div class="card">
      <div class="top-bar">
        <span class="user-badge">${t.user}</span>
        <button class="fav-btn${t.liked?' active':''}" onclick="toggleLike(${idx})" title="Favori">&#10084;</button>
      </div>
      <img src="${t.img}" alt="outil ${t.title}">
      <div class="card-body">
        <div class="card-title">${t.title}</div>
        <div class="card-meta"><span style="font-weight:600;">${t.meta}</span></div>
        <div class="card-price">${t.price} € /jour</div>
      </div>
      <div class="card-footer">${t.cat}</div>
    </div>`;
  });
}
function openLogin(e){
  e.preventDefault();
  document.getElementById('loginWindow').style.display = 'block';
}
function closeLogin(e){
  e.preventDefault();
  document.getElementById('loginWindow').style.display = 'none';
}
window.onload = showLocations;
</script>
</body>
</html>
