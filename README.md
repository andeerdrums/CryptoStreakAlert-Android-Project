# CryptoStreak Alert (Android Nativo — Kotlin + Jetpack Compose + Room)

Aplicativo Android nativo para monitoramento multi-par (até 5 pares USDT simultâneos com Configuração Global Única), alertas antecipados aos 30 segundos (`T - 30s`), rechecagem seletiva aos 5 segundos (`T - 5s`) e relatórios Diário, Semanal e Mensal persistidos localmente no Room, replicando integralmente o indicador Pine Script v6.

## Como compilar e gerar o `.apk`

### Opção 1 — Android Studio (Recomendado)
1. Extraia o arquivo `CryptoStreakAlert-Android-Project.zip`.
2. Abra a pasta `CryptoStreakAlert` no **Android Studio (Iguana / Jellyfish ou superior)** com JDK 17.
3. Aguarde a sincronização do Gradle.
4. No menu superior, clique em **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O arquivo instalável será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

### Opção 2 — Linha de Comando (Gradle)
```bash
gradle testDebugUnitTest
gradle assembleDebug
```

### Opção 3 — Sem instalar Android Studio (GitHub Actions)
1. Suba esta pasta para um repositório no GitHub.
2. O workflow `.github/workflows/build-apk.yml` executará automaticamente os testes unitários e disponibilizará o `app-debug.apk` pronto para download na aba **Actions**.

## Instalação no Celular (Android 8.0+ / API 26+)
1. Transfira `app-debug.apk` para o aparelho e toque para instalar (habilite "Instalar apps desconhecidos" se solicitado).
2. Ao abrir, conceda permissão de **Notificações**.
3. Na aba **Configurações**, toque em **Desativar Otimização de Bateria** para manter os alertas pontuais em segundo plano.
