# SDSLoader

SDSLoader é um protótipo de serviço Android escrito em C++ com Qt 5.9/QtAndroidExtras. O projeto demonstra a integração entre Qt, JNI e APIs Android para enumerar aplicativos instalados, detectar alterações de pacotes e solicitar o lançamento ou a abertura das informações de um aplicativo.

> **Estado do projeto:** protótipo inicial, identificado no último commit como “prototype, not tested”. Não é uma biblioteca pronta para produção e depende de classes Java externas que não estão incluídas neste repositório.

## Funcionalidades

- Executa como `QAndroidService`, sem interface gráfica própria.
- Enumera os aplicativos instalados no Android por meio de JNI.
- Representa cada aplicativo como `Application`, derivada de `QObject`.
- Exponde os dados por meio de `PackageManager`, derivado de `QAbstractListModel`.
- Disponibiliza os campos `name`, `packageName` e `category`.
- Ordena aplicativos adicionados pelo nome.
- Agrupa aplicativos pela primeira letra normalizada do nome.
- Usa `#` para nomes iniciados por número e `%` para caracteres fora dos intervalos reconhecidos.
- Mantém uma lista padrão de aplicativos sugeridos na primeira execução.
- Detecta instalações e remoções de pacotes Android em tempo real.
- Pode solicitar o lançamento de um aplicativo pelo nome do pacote.
- Pode abrir a tela de informações do aplicativo no sistema.
- Fornece dados fictícios quando compilado fora do Android para testes básicos do modelo.

## Tecnologias

- C++11
- Qt 5.9/Qt Android Extras
- `QAndroidService`
- `QAndroidJniObject` e JNI
- `QAbstractListModel`
- `QSettings`
- qmake

## Estrutura do projeto

```text
.
├── README.md                 Documentação do projeto
├── SDSLoader.pro             Projeto qmake e configuração das dependências
├── SDSLoader.pro.user        Configuração local do Qt Creator
├── main.cpp                  Ponto de entrada do serviço Android
├── application.h/.cpp        Representação de um aplicativo instalado
└── packagemanager.h/.cpp     Enumeração, modelo Qt e integração JNI
```

Não há diretórios separados de fontes, recursos QML, código Java/Kotlin ou testes automatizados neste commit.

## Como funciona

### Inicialização

O ponto de entrada está em [`main.cpp`](main.cpp).

1. Uma instância de `QAndroidService` é criada.
2. Organização, domínio e nome do aplicativo são definidos como `samsung`, `samsung.com` e `SDSLoader`.
3. A `Activity` Android é obtida por JNI.
4. Um `Intent` abre `com.android.settings.DevelopmentSettings`.
5. O serviço entra no loop de eventos com `a.exec()`.

### Representação dos aplicativos

[`application.h`](application.h) e [`application.cpp`](application.cpp) implementam `Application`:

- `name`: nome exibido do aplicativo;
- `packageName`: identificador Android do pacote;
- `category`: letra usada para agrupamento.

A categoria é calculada pelo primeiro caractere do nome após remoção de vários sinais diacríticos. Nomes vazios recebem uma categoria de espaço; nomes que começam com número recebem `#`.

### Gerenciamento de pacotes

[`packagemanager.h`](packagemanager.h) e [`packagemanager.cpp`](packagemanager.cpp) implementam `PackageManager`, derivado de `QAbstractListModel`.

Os papéis Qt expostos são:

| Papel | Nome utilizado pelo modelo |
|---|---|
| `NameRole` | `name` |
| `PackageNameRole` | `packageName` |
| `CategoryRole` | `category` |

Métodos importantes:

- `registerBroadcast()` — registra o receptor de pacotes;
- `retrievePackages()` — obtém os aplicativos instalados;
- `launchApplication(application)` — solicita o lançamento pelo nome do pacote;
- `openApplicationInfo(packageName)` — abre as informações do aplicativo;
- `indexOfSection(section)` — retorna a posição inicial de uma categoria;
- `addApplicationToGrid(name, packageName)` — encaminha um aplicativo para o cliente;
- `testJNICall()` — método experimental para testar JNI.

Na plataforma Android, o código referencia as seguintes classes Java externas:

- `com.iktwo.qutelauncher.Application`
- `com.iktwo.qutelauncher.QuteLauncher`
- `com.iktwo.qutelauncher.PackageChangedReceiver`
- `com.samsung.qutelauncher.QuteLauncher`

Essas classes não fazem parte deste repositório. Sem elas, o projeto não pode acessar todas as operações propostas.

### Atualizações de pacotes

O gerenciador registra os broadcasts:

- `android.intent.action.PACKAGE_ADDED`
- `android.intent.action.PACKAGE_REMOVED`

Callbacks JNI inserem ou removem elementos em `mApplications` e recalculam as seções alfabéticas.

## Arquivo de build

O projeto é definido por [`SDSLoader.pro`](SDSLoader.pro):

```qmake
QT -= gui
QT += androidextras
CONFIG += c++11 console
CONFIG -= app_bundle
```

O projeto inclui:

- `main.cpp`
- `packagemanager.cpp`
- `application.cpp`
- `packagemanager.h`
- `application.h`

Há referências a Qt Android Extras e à biblioteca `Qt5ServiceSupport`.

## Pré-requisitos

Para tentar compilar o projeto são necessários:

- Qt com suporte Android;
- módulo `Qt Android Extras`;
- Android SDK e NDK compatíveis com o Qt utilizado;
- C++11;
- qmake;
- Qt Creator ou outro ambiente de build para Android;
- classes Java externas usadas nas chamadas JNI;
- permissões Android compatíveis com a versão instalada no dispositivo.

## Compilação

O arquivo de projeto usa um caminho antigo e específico:

```text
../../../../Qt5.9/5.11.0/android_armv7/
```

Esse caminho precisa ser ajustado para a instalação real do Qt antes da compilação.

Fluxo conceitual:

```bash
git clone https://github.com/robertoborgesqt/loader.git
cd loader
```

Depois:

1. Abra `SDSLoader.pro` no Qt Creator.
2. Selecione ou configure um kit Android compatível.
3. Ajuste os caminhos Qt e de Android Extras.
4. Inclua as classes Java referenciadas pelo JNI.
5. Compile e execute em um dispositivo ou emulador.

O repositório não fornece CMake, Gradle, Makefile, script de build, Android Manifest completo ou APK.

## Execução fora do Android

Os principais métodos são protegidos por `#ifdef Q_OS_ANDROID`.

Fora do Android:

- `retrievePackages()` cria uma lista de aplicativos fictícios;
- `launchApplication()` não executa ação;
- `openApplicationInfo()` não executa ação;
- os métodos de broadcast e JNI não são compilados;
- o modelo ainda pode ser utilizado para testes básicos no desktop.

## Persistência

O código utiliza `QSettings` com o conjunto de chaves `packages`.

Na primeira execução no Android, são sugeridos aplicativos como:

- Discador e contatos;
- Chrome;
- Câmera e galeria;
- YouTube e Gmail;
- WhatsApp e Facebook;
- Google Maps, Earth e Calendar;
- Google Play Store;
- Configurações do sistema.

No desktop são usados os pacotes fictícios `com.aero`, `com.andate` e `com.basurto`.

## Limitações conhecidas

- Projeto antigo baseado em Qt 5.9/Qt Android Extras.
- Dependência de classes Java ausentes neste repositório.
- Caminhos locais do Qt estão fixados em `SDSLoader.pro`.
- Mistura de pacotes `com.iktwo` e `com.samsung`.
- Uso de APIs antigas, como `QRegExp` e JNI manual.
- Não há Android Manifest ou atividades Java completas.
- Não há interface QML ou UI neste repositório.
- Não há testes automatizados, CI ou versão publicada de APK.
- `SDSLoader.pro.user` contém configurações locais do Qt Creator e não é necessário ao projeto.
- O gerenciador não inclui uma implementação completa de persistência das seleções.
- A implementação pode exigir adaptações para permissões e APIs Android modernas.
- Há risco de vazamento de objetos `Application` não desalocados pelo modelo.

## Possíveis melhorias

- Migrar para APIs Qt Android modernas ou para uma integração Java/Kotlin mais clara.
- Incluir as classes Java necessárias dentro do repositório.
- Substituir JNI manual por uma ponte segura e documentada.
- Adicionar Android Manifest, ícones e configuração completa do APK.
- Remover os caminhos Qt absolutos do projeto qmake.
- Migrar `QRegExp` para APIs Qt modernas.
- Implementar persistência completa com `QSettings` ou outra solução.
- Corrigir a liberação dos objetos armazenados em `mApplications`.
- Adicionar testes unitários para `Application` e `PackageManager`.
- Adicionar integração QML com um exemplo funcional.
- Adicionar CI, licença e instruções de distribuição.

## Histórico

O repositório possui dois commits:

- `79ef36b` — commit inicial;
- `a1cc13b` — “prototype, not tested”.

## Licença

Nenhuma licença foi definida no repositório. Até que uma licença seja adicionada, o uso e a redistribuição devem ser tratados apenas com autorização do proprietário.
