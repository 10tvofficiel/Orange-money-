# Orange-money-
 10tv 
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>10TV - LA TV DU PEUPLE 🇨🇲</title>
<style>
body{margin:0;font-family:Arial,sans-serif;background:#000;color:#fff;padding-bottom:75px}
.logo-container{text-align:center;padding:20px 0;background:#000;border-bottom:2px solid #FFD500}
.logo{width:140px;height:auto}
header{background:linear-gradient(90deg,#FFD500,#E6C000);color:#000;padding:12px;text-align:center;font-weight:bold;font-size:18px}
.subheader{text-align:center;color:#aaa;font-size:13px;padding:8px 0;background:#111}
.page{display:none;padding:10px}.active{display:block}
.card{background:#111;margin:10px 0;padding:15px;border-radius:15px;border:1px solid #222}
.card h2,.card h3{margin-top:0;color:#FFD500}
button{background:linear-gradient(90deg,#FFD500,#E6C000);border:0;padding:12px;border-radius:10px;font-weight:bold;width:100%;margin-top:8px;color:#000;cursor:pointer;font-size:15px;transition:transform 0.1s}
button:active{transform:scale(0.98)}
input{width:92%;padding:11px;margin:5px 0;border-radius:10px;border:none;background:#222;color:#fff}
input::placeholder{color:#888}
nav{position:fixed;bottom:0;width:100%;background:#111;display:flex;justify-content:space-around;padding:10px 0;border-top:2px solid #FFD500}
nav span{color:#FFD500;font-size:12px;cursor:pointer;text-align:center;padding:4px 0;flex:1}
nav span small{display:block;color:#888;font-size:9px;margin-top:2px}
.en-direct{background:#B71C1C;color:#fff;padding:3px 8px;border-radius:5px;font-size:12px;font-weight:bold;display:inline-block;animation:clignote 2s infinite}
@keyframes clignote{0%,100%{opacity:1}50%{opacity:0.5}}
.horaire-item{padding:8px 0;border-bottom:1px solid #222}
.horaire-item:last-child{border-bottom:none}
.horaire-heure{color:#FFD500;font-weight:bold}
.actualite-item{border-left:3px solid #FFD500;padding-left:10px;margin:8px 0}
.whatsapp{background:#25D366;color:#fff !important}
.success{color:#4CAF50;text-align:center;margin-top:10px;display:none}
</style>
</head>
<body>

<!-- 🖼️ TON LOGO 10TV AFFICHÉ ICI -->
<div class="logo-container">
  <img src="logo-10tv.png" alt="10TV" class="logo">
</div>

<header>10TV - LA TV DU PEUPLE 🇨🇲</header>
<div class="subheader">« L'information au cœur de tous »</div>

<!-- ===== PAGE ACCUEIL ===== -->
<div id="accueil" class="page active">
  <div class="card">
    <h2>🔴 EN DIRECT <span class="en-direct">LIVE</span></h2>
    <p><strong>Journal Télévisé — 20h00</strong></p>
    <p>Yaoundé, Cameroun · L'information au cœur du peuple</p>
    <button onclick="alert('📺 Le direct démarre bientôt ! Revenez à 20h.')">▶ REGARDER MAINTENANT</button>
  </div>

  <div class="card">
    <h3>📰 À la une</h3>
    <div class="actualite-item">
      <p><strong>Marché Mokolo</strong><br>La vie du peuple au quotidien</p>
    </div>
    <div class="actualite-item">
      <p><strong>10TV au cœur du Monde</strong><br>Une perspective camerounaise</p>
    </div>
    <div class="actualite-item">
      <p><strong>Économie locale</strong><br>Les initiatives qui changent nos villes</p>
    </div>
  </div>

  <div class="card">
    <h3>⭐ Devenir VIP — 2 000 FCFA/mois</h3>
    <p>✅ Accès aux lives en avance<br>✅ Rediffusions illimitées<br>✅ Publier tes annonces gratuitement</p>
    <button onclick="show('paiement')">DEVENIR VIP</button>
  </div>
</div>

<!-- ===== PAGE VIDÉOS ===== -->
<div id="videos" class="page">
  <div class="card">
    <h2>🎬 Rediffusions</h2>
    <p style="color:#888;font-size:14px;margin-top:-8px">Revoir nos émissions passées</p>
    
    <div class="card" style="background:#1a1a1a;margin:8px 0">
      <h4 style="margin:0;color:#FFD500">📺 JT 20h — 26 Novembre</h4>
      <p style="font-size:13px;color:#aaa">Le journal complet de la veille</p>
      <button style="width:auto;padding:8px 15px;font-size:13px">▶ Voir</button>
    </div>
    
    <div class="card" style="background:#1a1a1a;margin:8px 0">
      <h4 style="margin:0;color:#FFD500">🗣️ Rencontre : Cent Soltano</h4>
      <p style="font-size:13px;color:#aaa">Portrait d'un artiste camerounais</p>
      <button style="width:auto;padding:8px 15px;font-size:13px">▶ Voir</button>
    </div>
    
    <div class="card" style="background:#1a1a1a;margin:8px 0">
      <h4 style="margin:0;color:#FFD500">🌍 Focus : Nos marchés</h4>
      <p style="font-size:13px;color:#aaa">Plongée au cœur de Mokolo</p>
      <button style="width:auto;padding:8px 15px;font-size:13px">▶ Voir</button>
    </div>
  </div>
</div>

<!-- ===== PAGE PROGRAMME ===== -->
<div id="programme" class="page">
  <div class="card">
    <h2>📅 Programme de la semaine</h2>
    
    <div class="horaire-item">
      <span class="horaire-heure">20:00</span> — <strong>Journal Télévisé</strong><br>
      <small style="color:#888">Tous les soirs du Lundi au Vendredi</small>
    </div>
    
    <div class="horaire-item">
      <span class="horaire-heure">09:00</span> — <strong>Échos du Matin</strong><br>
      <small style="color:#888">Actualité et débats — Lundi, Mercredi, Vendredi</small>
    </div>
    
    <div class="horaire-item">
      <span class="horaire-heure">14:00</span> — <strong>Magazine : Art & Culture</strong><br>
      <small style="color:#888">Rencontres et portraits — Mardi & Jeudi</small>
    </div>
    
    <div class="horaire-item">
      <span class="horaire-heure">Samedi 18:00</span> — <strong>Le Grand Journal du Week-End</strong><br>
      <small style="color:#888">L'actualité de la semaine</small>
    </div>
    
    <div class="horaire-item">
      <span class="horaire-heure">Dimanche</span> — <strong>Best Of & Rediffusions</strong><br>
      <small style="color:#888">Toute la journée</small>
    </div>
  </div>
</div>

<!-- ===== PAGE ANNONCES ===== -->
<div id="annonces" class="page">
  <div class="card">
    <h2>📢 Publier une annonce</h2>
    <p style="font-size:14px;color:#aaa">Faites connaître votre boutique à des milliers de Camerounais</p>
    <input placeholder="Nom de votre boutique">
    <input placeholder="Ce que vous vendez ou proposez">
    <input placeholder="Prix en FCFA">
    <input placeholder="Votre WhatsApp / Téléphone">
    <button onclick="show('paiement')">PUBLIER — 1 000 FCFA</button>
  </div>
  
  <div class="card">
    <h3>🏪 Annonces en cours</h3>
    <div class="actualite-item">
      <p><strong>Boutique Marie — Mokolo</strong><br>👗 Robes à partir de 5 000 FCFA<br>📞 690 000 000</p>
    </div>
    <div class="actualite-item">
      <p><strong>Atelier K — Impression & Design</strong><br>🖨️ Flyers, cartes, affiches — Qualité pro<br>📞 670 000 000</p>
    </div>
  </div>
</div>

<!-- ===== PAGE PAIEMENT ===== -->
<div id="paiement" class="page">
  <div class="card">
    <h2>💰 Paiement Mobile Money</h2>
    <p><strong>MTN MoMo / Orange Money</strong></p>
    <p>Envoyez le montant au numéro :</p>
    <p style="font-size:22px;font-weight:bold;text-align:center;color:#FFD500">+237 687 82 27 45</p>
    <input placeholder="Votre numéro MoMo utilisé pour payer">
    <button onclick="document.getElementById('conf').style.display='block'" style="background:#25D366">✅ J'AI PAYÉ</button>
    <div id="conf" class="success">✅ Merci ! Envoyez la capture d'écran par WhatsApp pour valider.</div>
  </div>
  
  <div class="card">
    <h3>💬 Besoin d'aide ?</h3>
    <button class="whatsapp" onclick="window.open('https://wa.me/237687822745')">📱 OUVRIR WHATSAPP</button>
  </div>
</div>

<!-- ===== PAGE COMPTE ===== -->
<div id="compte" class="page">
  <div class="card">
    <h2>👤 Mon Compte 10TV</h2>
    <p><strong>Nom :</strong> Invité</p>
    <p><strong>Ville :</strong> Yaoundé, Cameroun</p>
    <p><strong>Contact :</strong> +237 687 82 27 45</p>
    <p><strong>Abonnement :</strong> ⭐ Gratuit</p>
    <p style="color:#FFD500">→ Devenez VIP pour plus de fonctionnalités</p>
    <button onclick="show('paiement')">PASSER EN VIP</button>
  </div>
  
  <div class="card">
    <h3>📲 Installer l'app sur
