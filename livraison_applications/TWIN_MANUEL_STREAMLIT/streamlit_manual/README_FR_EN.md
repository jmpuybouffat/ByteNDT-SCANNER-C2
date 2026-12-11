# BYTE NDT — twin manuel nozzle / manual nozzle twin

Application dédiée au contrôle manuel, formation et exécution numérique. PA séparé ; moteur nozzle direct et scalaire.

## Local

```sh
pip install -r streamlit_manual/requirements.txt
streamlit run streamlit_manual/app.py
```

FR : Langue et reprise JSON se font par validation explicite du formulaire. Sauvegarder le JSON du twin avant de recharger, changer de langue ou fermer l’onglet. Les gestes de scan restent dans le navigateur. Les JSON chargés restent en mémoire de session : le code ne les écrit ni sur disque ni dans Git. Examiner séparément les garanties de l’hébergeur.

EN: Language and JSON recovery require explicit form submission. Save twin JSON before reload, language change or closing. Scan interactions stay in the browser. Uploaded JSON stays in session memory; app code does not write it to disk or Git. Assess hosting-provider guarantees separately.

## Streamlit Community Cloud

Repository: `jmpuybouffat/ByteNDT-SCANNER-C2`.
Branch: `livraison/videos-c1-c2-revue02-2026-11-24`.
Main file: `livraison_applications/TWIN_MANUEL_STREAMLIT/streamlit_manual/app.py`.

Create a separate app. Existing nozzle and PA applications are not changed. Downloading this package does not deploy a live service. Final cloud creation requires the account owner's deployment session.

## Access / accès

An optional shared password gate is available. Set `manual_access_password` in Streamlit Secrets (never in Git or a shared report). Without that secret, the app is an unauthenticated review instance. This shared password is not per-user authorization or industrial dossier isolation. Use authenticated private hosting and an appropriate data policy before confidential industrial use. Instructor is a teaching display, not authentication. Keep real exports out of public repositories. No headset integration or physical registration is verified by this wrapper.
