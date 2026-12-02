# Barriguinha — Calculadora Gestacional

Aplicativo Android que calcula a idade gestacional e acompanha a gestação semana a semana.
Funciona totalmente offline e não solicita nenhuma permissão.

O app é a página `www/index.html` (HTML, CSS e JavaScript puro) empacotada em um WebView Android, sem nenhuma alteração no front-end.

## Funcionalidades

**Cálculo da idade gestacional por quatro métodos**
- **DUM:** primeiro dia da última menstruação
- **Ultrassom:** data do exame e idade gestacional informada no laudo
- **FIV:** data da transferência e dia do embrião (D2 a D6)
- **DPP:** data provável do parto já informada pelo médico

Também é possível calcular para outra data além de hoje.

**Resultado**
- Idade gestacional em semanas e dias, trimestre e mês de gestação
- Classificação de termo (precoce, completo, tardio, pós-termo)
- Data provável do parto, dias restantes, DUM equivalente e concepção estimada
- Barra de progresso da gestação

**Acompanhamento**
- **Semana a semana (4 a 42):** tamanho do bebê, desenvolvimento, mudanças na gestante, exames da semana e sinais de alerta
- **Calendário da gestação** com os marcos principais, indicando o que já passou, o que é agora e o que vem a seguir
- **Cronograma do pré-natal**
- **Calendário de vacinas da gestante**
- **Tabela de correspondência entre semanas e meses**

O último cálculo fica salvo e é restaurado ao abrir o app.

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Interface | HTML, CSS e JavaScript puro (arquivo único) |
| Armazenamento | `localStorage` do WebView |
| App Android | Java (Activity com WebView) |
| Empacotamento | aapt, dx, zipalign e apksigner (sem Gradle) |

## Estrutura do projeto

```text
barriguinha-app/
├── www/
│   └── index.html                # aplicação completa
├── android/
│   ├── AndroidManifest.xml
│   ├── src/br/com/barriguinha/app/MainActivity.java
│   ├── res/                      # ícone e nome do app
│   └── release.keystore          # chave de assinatura
└── build-apk.sh                  # script de geração do APK
```

## Como funciona o cálculo

Todos os métodos são convertidos para uma **DUM equivalente**. A partir dela são obtidos:

- **Idade gestacional:** dias entre a DUM e a data de referência
- **DPP:** DUM + 280 dias
- **Concepção estimada:** DUM + 14 dias. Na FIV, é a data da transferência menos o dia do embrião.

As datas são tratadas em UTC, para evitar erros de fuso horário e de horário de verão.

## Executando no navegador

Basta abrir o arquivo `www/index.html` em qualquer navegador. Não há dependências nem build.

## Gerando o APK

Requer Linux (ou WSL no Windows):

```bash
sudo apt install android-sdk-platform-23 aapt apksigner zipalign dalvik-exchange openjdk-21-jdk
VERSION_CODE=2 VERSION_NAME=1.1 ./build-apk.sh
```

O arquivo `barriguinha.apk` é gerado na raiz do projeto.

- Para atualizar o app, substitua o `www/index.html` e gere novamente.
- Aumente o `VERSION_CODE` a cada nova versão.
- O script pede a senha da chave de assinatura (ou use a variável `KS_PASS`). A chave e a senha não ficam no repositório.
- Use sempre o mesmo `android/release.keystore`. Só APKs assinados com a mesma chave podem ser instalados por cima da versão anterior sem apagar o último cálculo salvo.

## Instalação no celular

1. Copie o APK para o aparelho e abra o arquivo.
2. Permita a instalação de apps desta fonte quando o Android solicitar.
3. Se o Play Protect exibir um aviso, toque em **Mais detalhes → Instalar mesmo assim**.

Requer Android 7.0 ou superior.

## Aviso

O Barriguinha é uma ferramenta informativa e não substitui a avaliação médica. A idade gestacional deve ser confirmada pelo ultrassom e pela equipe que acompanha o pré-natal. Em caso de sinais de alerta, procure atendimento imediatamente.
