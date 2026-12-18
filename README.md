```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#173b70">

  <title>IK SCHOOL - Scanner</title>

  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      max-width: 420px;
      margin: auto;
      padding: 12px;
      background: #f1f5f9;
      color: #0f172a;
    }

    h2 {
      text-align: center;
      color: #173b70;
    }

    select, input, button {
      font-size: 16px;
      padding: 12px;
      border-radius: 6px;
      border: 1px solid #cbd5e1;
    }

    select {
      width: 100%;
      margin-bottom: 12px;
    }

    .row {
      display: flex;
      gap: 8px;
      margin-top: 12px;
    }

    input {
      flex: 1;
      min-width: 0;
    }

    button {
      background: #173b70;
      color: #fff;
      border: 0;
      cursor: pointer;
    }

    button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    #reader {
      width: 100%;
      margin: 12px auto;
      overflow: hidden;
      border-radius: 8px;
    }

    #out {
      padding: 14px;
      border-radius: 8px;
      background: #fff;
      font-weight: bold;
      white-space: pre-line;
      margin-top: 15px;
      text-align: center;
    }

    #changer {
      width: 100%;
      margin-top: 12px;
      background: #475569;
    }
  </style>
</head>

<body>

  <h2>IK SCHOOL - Scanner</h2>

  <select id="type">
    <option value="ENTREE">Entrée</option>
    <option value="SORTIE">Sortie</option>
    <option value="CONTROLE">Contrôle</option>
  </select>

  <div id="reader"></div>

  <div class="row">
    <input
      id="manuel"
      type="text"
      placeholder="Matricule ou douchette"
      autocomplete="off"
    >

    <button id="valider" type="button">Valider</button>
  </div>

  <p id="out">Prêt à scanner.</p>

  <button id="changer" type="button">
    Changer le code secret
  </button>

  <script>

    const URL_API = 'https://script.google.com/macros/s/AKfycbyGfz0o_sG-yuQf2s6pVXQZG6gvrziDdYucIV8JuBLSxt772OX4Wzk49jG1wzbq4Ao2/exec';

    const $ = id => document.getElementById(id);

    let secret = '';
    let dernier = '';
    let temps = 0;
    let occupe = false;

    function demanderSecret() {
      const nouveau = prompt('Code secret');

      if (nouveau !== null) {
        secret = nouveau.trim();
      }
    }

    function afficher(texte, couleur) {
      $('out').textContent = texte;
      $('out').style.background = couleur || '#fff';
    }

    async function envoyer(code) {

      if (occupe) {
        afficher('Patientez...', '#fef3c7');
        return;
      }

      if (!secret) {
        afficher('Veuillez saisir le code secret.', '#fecaca');
        demanderSecret();
        return;
      }

      occupe = true;
      $('valider').disabled = true;

      afficher('Envoi en cours...', '#dbeafe');

      try {

        const r = await fetch(URL_API, {
          method: 'POST',
          body: JSON.stringify({
            secret: secret,
            code: code,
            type: $('type').value
          })
        });

        if (!r.ok) {
          throw new Error('Réponse serveur : ' + r.status);
        }

        const d = await r.json();

        const couleur =
          d.status === 'OK'
            ? '#bbf7d0'
            : (
                d.status === 'DUPLICATE' ||
                d.status === 'INACTIVE'
              )
              ? '#fef3c7'
              : '#fecaca';

        const classe = d.eleve
          ? ' (' + d.eleve.classe + ')'
          : '';

        afficher(
          (d.message || 'Réponse reçue') +
          '\n' +
          (d.nomComplet || '') +
          classe,
          couleur
        );

        if (navigator.vibrate) {
          navigator.vibrate(150);
        }

      } catch (e) {

        dernier = '';

        afficher(
          'Erreur réseau : scan non confirmé, réessayez.',
          '#fecaca'
        );

        console.error(e);

      } finally {

        occupe = false;
        $('valider').disabled = false;

      }
    }

    function validerManuel() {

      const code = $('manuel').value.trim();

      if (!code) {
        return;
      }

      $('manuel').value = '';

      envoyer(code);
    }

    $('valider').onclick = validerManuel;

    $('manuel').onkeydown = e => {
      if (e.key === 'Enter') {
        validerManuel();
      }
    };

    $('changer').onclick = demanderSecret;

    demanderSecret();

    if (typeof Html5Qrcode === 'undefined') {

      afficher(
        'Librairie QR non chargée. Saisissez le matricule.',
        '#fecaca'
      );

    } else {

      const scanner = new Html5Qrcode('reader');

      scanner.start(
        { facingMode: 'environment' },

        {
          fps: 10,
          qrbox: 220
        },

        code => {

          if (
            occupe ||
            (code === dernier && Date.now() - temps < 3000)
          ) {
            return;
          }

          dernier = code;
          temps = Date.now();

          envoyer(code);

        }

      ).catch(e => {

        afficher(
          'Caméra indisponible : ' + e,
          '#fecaca'
        );

        console.error(e);

      });

    }

  </script>

</body>
</html>
```
