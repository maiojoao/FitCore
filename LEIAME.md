# FitCore · app Android (perfil utilizador)

App do telemóvel do FitCore, em **Kotlin com ecrãs em XML e ViewBinding**, feita com o que se deu nas aulas
(Activities, Intents, Fragments, ActionBar, Volley, RecyclerView, SharedPreferences, strings.xml).
Fala com a API em PHP do site; nunca liga diretamente à base de dados.
Todos os pedidos passam pelo `api.php` do site, que vai buscar o módulo à pasta `api\`
(ex.: `api.php?modulo=hoje` corre `api\hoje.php`; `api.php?modulo=exercicio&item=7` corre `api\exercicio.php`).

## Como pôr a funcionar

1. Abre esta pasta no **Android Studio** (File › Open › `AndroidStudioProjects\FitCore`).
2. Escolhe o emulador e carrega em **Run**. O emulador (ou o telemóvel) só precisa de internet.
3. Entra com a conta de utilizador de teste. O email e a palavra-passe estão no comentário dos dados de exemplo
   de `bd/fitcore_bd_simples.sql` (no projeto do site). Para demonstrar, usa `maria@fitcore.local`:
   tem treino todos os dias da semana.

A app fala com o site no **servidor da universidade**:
`https://esan-tesp-ds-paw.web.ua.pt/tesp-ds-g6/projeto/web/` (o `ENDERECO` em `dados/Api.kt`).
Como o servidor usa `https`, o `AndroidManifest.xml` não precisa do `usesCleartextTraffic`
(esse só faz falta para servidores com `http`, sem "s", como o XAMPP).

## Organização

A app tem **4 Activities** e **4 fragmentos**:
- `LoginActivity` — o ecrã de login (o primeiro a abrir). Fundo preto com o logo, o nome e a frase da app;
  por baixo, um cartão branco com o título "Entra na tua conta", o email (ícone do envelope), a palavra-passe
  (ícone do cadeado e o "olho" para a ver) e o botão "Entrar"; no fim, "Ainda não tens conta?" com o botão
  **Criar conta** e uma ajuda para quem se esqueceu da palavra-passe.
- `RegistoActivity` — criar conta. Abre-se no login com um `Intent`. Pede o nome, o email e a palavra-passe duas vezes,
  confirma os campos (vazios, email, pelo menos 8 caracteres, as duas iguais) e envia `POST api.php?modulo=registar`.
  A conta nova é de utilizador e fica logo com login feito (o servidor devolve o token, como no login).
  Ainda não tem treinador nem plano: o "Treino de hoje" diz isso até o ginásio lhe dar um plano.
  "Já tens conta? Entra" (ou o botão voltar) volta ao login.
- `PrincipalActivity` — depois do login. Tem a barra de cima (`Toolbar`) com o logo e o menu e, por baixo,
  o espaço `placeholder` (`FragmentContainerView` em `activity_principal.xml`) onde aparece um fragmento de cada vez:
  `HojeFragment` (o primeiro), `PlanoFragment`, `CalendarioFragment` e `PerfilFragment`.
- `ExercicioActivity` — o detalhe de um exercício. Abre-se com um `Intent` + `putExtra` a partir do
  "Treino de hoje" ou do "O meu plano", e fecha-se com `finish()`.

```
app/src/main/java/pt/fitcore/app/
├── LoginActivity.kt, RegistoActivity.kt, PrincipalActivity.kt, ExercicioActivity.kt   (as 4 Activities)
├── fragment/   HojeFragment, PlanoFragment, CalendarioFragment, PerfilFragment
│               e EcraFragment (a base deles: título da barra e entrada do menu)
├── adapter/    ExerciciosAdapter e TreinosAdapter (as duas listas RecyclerView, com o seu ViewHolder)
├── model/      Exercicio e Treino (os dados de cada cartão das listas)
├── dados/      Api.kt (pedidos com o Volley) e Sessao.kt (login guardado, SharedPreferences)
└── comum/      BaseActivity.kt, Formatar.kt

app/src/main/res/
├── layout/     activity_login.xml, activity_principal.xml, activity_exercicio.xml (as Activities),
│               fragment_*.xml (os fragmentos), item_*.xml (os cartões das listas)
│               e a parte repetida numeros_exercicio.xml
├── drawable/   o logo, os ícones do menu e os fundos
├── menu/       menu_principal.xml (o menu da barra de cima)
├── mipmap-anydpi/  o ícone da app
├── values/     textos em português (strings.xml), cores (colors.xml) e estilos (themes.xml)
└── values-en/  textos em inglês (strings.xml)

app/src/test/java/pt/fitcore/app/          testes no computador
app/src/androidTest/java/pt/fitcore/app/   testes no emulador
```

## Ecrãs

| Ecrã | Ficheiros | Pedido à API |
|---|---|---|
| 1 · Login | `LoginActivity.kt`, `activity_login.xml` | `POST api.php?modulo=entrar` |
| Criar conta | `RegistoActivity.kt`, `activity_registo.xml` | `POST api.php?modulo=registar` |
| (barra + menu) | `PrincipalActivity.kt`, `activity_principal.xml`, `menu_principal.xml` | `POST api.php?modulo=sair` |
| 2 · Treino de hoje | `fragment/HojeFragment.kt`, `adapter/ExerciciosAdapter.kt`, `fragment_hoje.xml`, `item_exercicio.xml` | `GET api.php?modulo=hoje`, `POST api.php?modulo=feito` |
| 3 · Detalhe do exercício | `ExercicioActivity.kt`, `activity_exercicio.xml` | `GET api.php?modulo=exercicio&item=N`, `POST api.php?modulo=feito` |
| 4 · O meu plano | `fragment/PlanoFragment.kt`, `adapter/TreinosAdapter.kt`, `fragment_plano.xml`, `item_treino.xml`, `item_linha_exercicio.xml` | `GET api.php?modulo=plano` |
| 5 · Perfil (dados da pessoa, sair) | `fragment/PerfilFragment.kt`, `fragment_perfil.xml` | `GET api.php?modulo=perfil` |
| 6 · Calendário | `fragment/CalendarioFragment.kt`, `fragment_calendario.xml` | `GET api.php?modulo=calendario&mes=AAAA-MM` |

## Lista obrigatória do professor (onde está cada ponto)

| Ponto | Onde está | Como mostrar |
|---|---|---|
| Login + segurar login + logout | `LoginActivity.entrar()` faz `POST api.php?modulo=entrar` e guarda o token em `Sessao.entrou()` (SharedPreferences). Ao abrir a app, `LoginActivity.onCreate` vê que há token e passa logo para a `PrincipalActivity` com `finish()`. "Sair" (menu ou Perfil) → `PrincipalActivity.confirmarSair()` / `sair()`: pergunta, chama `api.php?modulo=sair`, apaga o token (`Sessao.saiu()`) e volta ao login (`BaseActivity.voltarAoLogin`) | Entrar, fechar a app e abrir outra vez (entra sozinha); depois Sair |
| Get JSON + RecyclerView | `HojeFragment.mostrarTreino()` lê o JSON de `api.php?modulo=hoje` com um `for (i in 0 until lista.length())`, cria objetos `model/Exercicio` e entrega-os ao `adapter/ExerciciosAdapter` (`RecyclerView`, `LinearLayoutManager`, cartões `item_exercicio.xml`). O mesmo em `PlanoFragment` + `TreinosAdapter` | Abrir o "Treino de hoje" e o "O meu plano" |
| Detalhe do item | `PrincipalActivity.abrirExercicio()` abre a `ExercicioActivity` com `Intent` + `putExtra("item")` e `putExtra("nome")`; ela lê-os com `getIntExtra` / `getStringExtra` e pede `api.php?modulo=exercicio&item=N` | Tocar em "Ver como se faz" num cartão, ou num exercício do plano |
| Menu | `res/menu/menu_principal.xml` + `PrincipalActivity.onCreateOptionsMenu` / `onOptionsItemSelected` (`when (item.itemId)`) | Os ícones e os três pontos na barra de cima |
| Logo | `res/drawable/logo_fitcore.xml` (desenho vetorial feito para o projeto). No ecrã de login, na barra (`supportActionBar?.setLogo(...)`) e no ícone da app (`res/mipmap-anydpi/ic_launcher.xml`) | Ver o login e a barra de cima |
| Internacionalização (I18N) | Português em `res/values/strings.xml` e inglês em `res/values-en/strings.xml`. Nenhum texto visível está escrito no código. A app segue o idioma do telemóvel | No emulador, mudar o idioma do sistema para English e abrir a app: fica toda em inglês |
| Navegação sem erros | Seta "←" da barra e botão voltar do telemóvel em todos os ecrãs; o menu nunca abre duas cópias do mesmo ecrã (`PrincipalActivity.abrirDoMenu` com `popBackStack`); respostas que chegam depois de sair de um ecrã são ignoradas (`EcraFragment.pedir`); token inválido (401) volta ao login com a mensagem; sem rede aparece o aviso e "Tentar outra vez"; rodar o ecrã não perde o ecrã nem o mês do calendário. Testado em `NavegacaoTest.kt` | Andar pelos ecrãs pelo menu, voltar atrás, rodar o ecrã |

## O que vem de cada aula

| Aula (PDF) | Onde está na app |
|---|---|
| pm_04 · Activity e ViewBinding | Todas as Activities: `private val binding by lazy { ...Binding.inflate(layoutInflater) }` e `setContentView` (em `BaseActivity.mostrar`) |
| pm_05 · Intent e extras | `PrincipalActivity.abrirExercicio` (`putExtra`) e `ExercicioActivity.onCreate` (`getIntExtra`, `getStringExtra(...) ?: ""`); `LoginActivity` → `PrincipalActivity` |
| pm_08 · Navegação e ActionBar | `setSupportActionBar(binding.toolbar)`, `setDisplayHomeAsUpEnabled(true)`, `setLogo`, `finish()` na seta "←" (`ExercicioActivity.onOptionsItemSelected`); menu em `res/menu/` |
| pm_09 · Fragment | `Fragment(R.layout.fragment_...)` + `FragmentHojeBinding.bind(view)` no `onViewCreated`; `supportFragmentManager.beginTransaction().replace(R.id.placeholder, ...).commit()`; 1.º fragmento só `if (savedInstanceState == null)` |
| pm_11 · Networking | Permissões `INTERNET` e `ACCESS_NETWORK_STATE` e `BaseActivity.verificarInternet()` (`ConnectivityManager` + `NetworkCapabilities`) |
| pm_15 · SharedPreferences | `dados/Sessao.kt` (`getSharedPreferences`, `edit()`, `putString`, `apply()`) |
| pm_16 · Volley | `dados/Api.kt`: `Volley.newRequestQueue`, `JsonObjectRequest` (GET e POST com `JSONObject`), cabeçalho `Authorization` no `getHeaders()`, `queue.add(request)` |
| pm_17 · RecyclerView | `model/` (dados), `adapter/` (Adapter com `class ViewHolder(itemView: View)` e `itemView.findViewById`), `item_*.xml` com `CardView` |
| pm_XML_I18N · strings | `res/values/strings.xml` + `res/values-en/strings.xml`, `translatable="false"` nos textos iguais em todos os idiomas |

O que das aulas **não** se usa na app: notificações, BroadcastReceiver, alarmes, animações de vistas,
permissões pedidas em tempo de execução e React Native. Não fazem falta para os ecrãs desta versão.

## Como funcionam os fragmentos

- Cada fragmento recebe o layout no construtor (`EcraFragment(R.layout.fragment_hoje)`) e liga o ViewBinding no
  `onViewCreated` (`binding = FragmentHojeBinding.bind(view)`).
- Todos herdam de `fragment/EcraFragment.kt`, que diz à `PrincipalActivity` o título da barra e qual a entrada
  do menu a esconder (`ecraAberto`, chamado no `onResume`). Também tem o `pedir()`: se a resposta do servidor
  chegar depois de se sair do ecrã, é ignorada (assim a app não rebenta).
- Abrir pelo menu (`PrincipalActivity.abrirDoMenu`): fecha o que estiver por cima do "Treino de hoje"
  (`popBackStack`) e põe o ecrã novo por cima (`replace` + `addToBackStack`). Por isso o "voltar" leva sempre ao
  "Treino de hoje" e nunca há dois ecrãs iguais abertos.
- Ao rodar o ecrã, o Android volta a criar a Activity e repõe sozinho o fragmento que estava aberto.

**Barra de cima e menu.** A `PrincipalActivity` e a `ExercicioActivity` têm a barra preta (`MaterialToolbar` com o id
`toolbar`, dentro do layout de cada uma) com o logo pequeno e o nome do ecrã. Na `PrincipalActivity` a barra tem o
menu `menu_principal.xml`: **Treino de hoje**, **O meu plano** e **Calendário** como ícones (se houver espaço);
**Perfil** e **Sair** nos três pontos. A entrada do ecrã onde se está fica escondida. Os ecrãs que não são o
"Treino de hoje" têm a seta "←" para voltar (o botão voltar do telemóvel faz o mesmo).


**Calendário.** Mostra os dias do mês numa grelha que começa à segunda-feira. Cada dia tem uma cor **e** uma marca:
✓ treino feito todo, ● feito em parte, × ficou por fazer; hoje tem um contorno preto. Tocar num dia com treino
mostra por baixo o nome do treino e "X de Y feitos". Por baixo há a legenda e o resumo do mês.

## Internacionalização (I18N)

A app está em **português** e **inglês** e **segue o idioma do telemóvel** (como nas aulas): com o telemóvel em
inglês, aparece em inglês; em português (ou noutro idioma qualquer), aparece em português. Não há nenhuma escolha dentro da app.

- `res/values/strings.xml` — todos os textos em português (o idioma por omissão).
- `res/values-en/strings.xml` — os mesmos nomes, com o texto em inglês.
- Os textos com `translatable="false"` (o nome "FitCore", ...) são iguais em todos os
  idiomas e ficam só no ficheiro português.
- Nenhum texto que se vê (nem o que o leitor de ecrã diz, `contentDescription`) está escrito no Kotlin ou nos XML
  dos ecrãs: está tudo em `@string/...` ou `R.string...`.

**Mostrar o inglês ao professor.** No emulador: Definições › Sistema › Idiomas › pôr **English** em primeiro lugar
e voltar a abrir a app. Para voltar ao português, pôr **Português** em primeiro lugar.
É o próprio Android que escolhe a pasta `values-en` ou `values`: não há código nenhum para isto.

**Datas, dias e meses.** A API manda as datas como `2026-11-13` e os dias da semana como números (1 = segunda).
A app escreve-os no idioma da app (`comum/Formatar.kt`), com os padrões de `strings.xml`
(`formato_data`, `formato_mes`, `formato_dia`): "dezembro de 2026" / "December 2026".

**Mensagens de erro.** O servidor só manda os erros em português, por isso a app escolhe a sua própria mensagem
pelo código da resposta (`mensagemDeErro` em `dados/Api.kt`):

| Código | No login | Nos outros ecrãs |
|---|---|---|
| sem ligação | "Sem internet…" se `verificarInternet()` diz que não há rede, senão "Sem ligação ao servidor…" | igual |
| 401 | "O email ou a palavra-passe estão errados." | volta ao login com "A tua sessão terminou…" |
| 403 | "Esta conta não pode entrar na app…" | — |
| 404 | — | "Não encontrámos este exercício…" |
| 409 | — | "Só podes marcar os exercícios do treino de hoje." |
| 500 ou mais | "O servidor teve um problema…" | igual |
| resposta sem JSON | "O servidor deu uma resposta inesperada…" | igual |
| outros | "Algo correu mal. Tenta outra vez." | igual |

**O que não é traduzido.** Os nomes dos exercícios, planos e treinos, as notas e as instruções vêm da base de dados
como o treinador os escreveu (em português). Não são textos da app.

## Testes automáticos

No computador (sem emulador): `gradlew.bat testDebugUnitTest`
- `FormatarTest.kt` — datas, meses e dias da semana em português e em inglês.
- `MensagemDeErroTest.kt` — a mensagem certa para cada código de erro.

No emulador (com internet: falam com o servidor da universidade), em `app/src/androidTest/java/pt/fitcore/app/`:
- `LoginTest.kt` — o logo aparece; login sem dados; palavra-passe errada; entrar a sério abre o "Treino de hoje" e guarda o login.
- `RegistoTest.kt` — "Criar conta" abre o registo e "Já tens conta? Entra" volta; avisos dos campos (vazios, email,
  palavra-passe curta ou diferente); email que já existe. Criar uma conta a sério só com `-e criarConta sim`.
- `HojeTest.kt` — o 1.º cartão mostra as repetições certas; "Marcar como feito" passa de "0 de N" para "1 de N"; rodar o ecrã não dá erro.
- `NavegacaoTest.kt` — com login guardado abre logo o "Treino de hoje"; cada entrada do menu abre o ecrã certo;
  o menu não abre duas vezes o mesmo ecrã; "Ver como se faz" abre o detalhe e a seta e o botão voltar regressam;
  no plano, tocar num exercício abre o detalhe; "Sair" pede confirmação e volta ao login; token inválido volta ao login com a mensagem.
- `CalendarioTest.kt` — mostra o mês e o dia de hoje; rodar o ecrã fica no mesmo mês.
- `IdiomaTest.kt` — cada idioma do telemóvel tem os seus textos (inglês, português; espanhol fica em português) e o login aparece no idioma do emulador.
- `ApiDeTeste.kt` — ajuda só dos testes: faz um pedido com o `Api.pedido` da app e espera pela resposta.

Os testes que entram na conta precisam da palavra-passe de teste como argumento `password`
(no Android Studio: Run › Edit Configurations › Instrumentation arguments). O valor está no comentário dos dados de
exemplo de `bd/fitcore_bd_simples.sql`. Sem ele, esses testes são saltados.

Na linha de comandos: `gradlew.bat assembleDebug assembleDebugAndroidTest --offline`, instalar os dois APK
(`adb install -r app-debug.apk` e `adb install -r -t app-debug-androidTest.apk`) e depois
`adb shell am instrument -w -r -e password <palavra-passe de teste> pt.fitcore.app.test/androidx.test.runner.AndroidJUnitRunner`.

## Regras de acessibilidade seguidas

- Letra nunca abaixo de 16 sp; botões com 56 dp de altura.
- Os ícones do menu e a seta "←" têm nome para o leitor de ecrã ("Treino de hoje", "O meu plano", "Calendário", "Voltar").
- O estado "feito" não se mostra só pela cor: o botão muda de texto ("✓ Feito · Desmarcar").
- Calendário: o estado de cada dia vê-se pela cor e por uma marca (✓ ● ×).
