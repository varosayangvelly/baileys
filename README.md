# @varoiyaapa/baileys

Fork dari XuRzzOffc/Baileys (turunan WhiskeySockets/Baileys), lisensi MIT.

## Install
Butuh Node.js 20+. Package ini ESM.

    npm install ./varoiyaapa-baileys

## Pakai

    import makeWASocket, { useMultiFileAuthState, Browsers } from '@varoiyaapa/baileys'

    const { state, saveCreds } = await useMultiFileAuthState('session')
    const sock = makeWASocket({ auth: state, browser: Browsers.varoiyaapa('Chrome') })
    sock.ev.on('creds.update', saveCreds)

    if (!state.creds.registered) {
      setTimeout(async () => console.log(await sock.requestPairingCode('628xxxxxxxxxx')), 3000)
    }
