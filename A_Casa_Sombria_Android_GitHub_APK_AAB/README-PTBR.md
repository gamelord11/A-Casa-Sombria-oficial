# A Casa Sombria — projeto Android para GitHub

Este projeto empacota o arquivo HTML do jogo em um aplicativo Android em tela cheia e modo paisagem.

## Como usar no GitHub

1. Extraia este ZIP.
2. Crie um repositório novo no GitHub (ou abra o repositório do seu jogo).
3. Envie **todo o conteúdo desta pasta** para a raiz do repositório. A pasta `.github` também precisa ser enviada.
4. Abra a aba **Actions** no GitHub.
5. Execute **Build APK and AAB** em **Run workflow** (ou faça um commit na branch `main`).
6. Quando terminar, abra a execução e baixe o artefato **A-Casa-Sombria-Android**. Dentro estarão o APK de teste e o AAB.

## Atenção: AAB para a Play Store

O APK de debug serve para instalar e testar no celular. O AAB só poderá ser enviado à Play Store se estiver assinado com uma chave de lançamento. Sem a chave configurada, o workflow gera um AAB não assinado, apenas para teste do processo.

Para assinar o AAB:
1. Crie/obtenha uma chave de assinatura Android (keystore) e guarde uma cópia segura.
2. No GitHub, entre em **Settings → Secrets and variables → Actions → New repository secret**.
3. Crie estes quatro secrets:
   - `ANDROID_KEYSTORE_BASE64`: conteúdo do arquivo `.jks` convertido para Base64.
   - `ANDROID_KEYSTORE_PASSWORD`: senha da keystore.
   - `ANDROID_KEY_ALIAS`: alias da chave.
   - `ANDROID_KEY_PASSWORD`: senha da chave.
4. Rode o workflow novamente. O AAB de release será assinado.

**Não envie a keystore nem as senhas ao repositório.** Guarde uma cópia segura: perder a chave pode impedir atualizações futuras do app.

## Observações sobre o jogo

- O HTML original foi mantido como `app/src/main/assets/index.html`.
- O jogo foi identificado como um arquivo único que contém os modos 2D e 3D, áudio e imagens incorporados.
- O código do modo 3D carrega Three.js pela internet (CDN). Por isso, o modo 3D precisa de conexão enquanto essa biblioteca não for incluída localmente.
- O app solicita permissão de internet e abre em paisagem/tela cheia.
- Teste o APK em diferentes celulares antes de publicar. Esta configuração ainda precisa de teste real no Android e revisão dos requisitos atuais da Play Console.
