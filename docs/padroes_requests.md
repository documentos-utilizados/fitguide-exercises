PADROES DE REQUESTS REMOTAS DO PROJETO FITGUIDE

1. REGRAS GERAIS DE REQUESTS E IDIOMA

Repositorio remoto: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises
Branch padrao: developer
Metodo HTTP: GET
Formato de resposta esperado: JSON em UTF-8 (exceto imagens de exercicios)
Cliente HTTP: OkHttpClient (connectTimeout 15s, readTimeout 20s)

Ordem de prioridade para resolucao do idioma no app:
1. Override explicito passado na chamada (ex: languageTagOverride na troca de idioma)
2. SharedPreferences fitguide_prefs, chave app_language_tag
3. AppCompatDelegate.getApplicationLocales()
4. Locale da configuracao do sistema (context.resources.configuration.locales[0] ou Locale.getDefault())

Padroes de sufixo e pasta de idioma usados nas URLs:
1. Notificacoes remotas: pasta ptbr (quando o idioma comeca com pt, ex: pt, pt-BR) ou pasta en (para ingles e qualquer outro idioma)
2. Categorias e niveis: arquivo pt.json (PT-BR) ou en.json (EN e demais idiomas)
3. Exercicios e treinos pre-definidos: sufixo _pt.json (PT-BR) ou _en.json (EN e demais idiomas)
4. Imagens de exercicios: caminho unico sem separacao por idioma

Regra importante de formato nas URLs do GitHub Raw:
Categorias e niveis usam /developer/database/... enquanto exercicios, treinos, imagens e notificacoes usam /refs/heads/developer/database/...


2. NOTIFICACOES REMOTAS (OBRIGATORIAMENTE VIA REQUEST WEB)

Politica de sincronizacao e cache:
1. A verificacao de atualizacao roda em toda abertura ou retorno do app em MainActivity.onStart() chamando RemoteNotificationManager.syncNotificationsIfUpdated(context).
2. Todas as requisicoes de notificacoes usam CacheControl.FORCE_NETWORK para evitar resposta em cache HTTP antigo.
3. Na troca de idioma em WorkoutViewModel.setAppLocale(languageTag), o app limpa o diretorio local e as chaves de SharedPreferences do idioma anterior e forca o download completo de todos os 6 arquivos JSON do novo idioma (forceDownloadAll = true).
4. Nao existe fallback hardcoded ou em strings.xml para mensagens de notificacao: se o item remoto nao estiver no cache, o gerador retorna null.
5. O cache em disco fica em filesDir/remote_notifications/{langFolder}/{grupo}.json.
6. As preferencias de controle ficam em SharedPreferences fitguide_remote_notifications_prefs:
   notif_last_modified_timestamp_{langFolder}: ultimo valor de last_modified sincronizado com sucesso
   notif_last_sync_timestamp_{langFolder}: timestamp em ms da ultima sincronizacao geral
   notif_group_fetched_at_{langFolder}_{grupo}: timestamp em ms do ultimo download do grupo
   notif_item_fetched_at_{langFolder}_{itemId}: timestamp em ms do ultimo download do item
7. O novo last_modified so e salvo quando todos os grupos alvo forem baixados sem erro e todos os 6 arquivos existirem no disco.

Endpoint de configuracao (unico para todos os idiomas):
URL: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/notifications/config_notifications.json

Campos esperados no JSON de configuracao (NotificationConfigResponse):
last_modified (String, obrigatorio, nao pode ser vazio): identificador da versao/data da ultima modificacao
last_modified_group (Array de Strings): lista dos nomes de grupos alterados; se vier vazio ou sem correspondencia com os 6 grupos suportados, o app baixa todos os 6 grupos

Padrao de link dos grupos de notificacao:
PT-BR: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/notifications/ptbr/{grupo}.json
EN: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/notifications/en/{grupo}.json

Nomes exatos dos 6 arquivos verificados (na ordem deterministica de carregamento):
1. comeback_missed_days.json
2. in_workout_performance.json
3. muscle_evolution_balance.json
4. post_workout.json
5. streak_consistency.json
6. workout_call.json

Schema esperado dentro de cada arquivo de grupo (RemoteNotificationGroup):
group (String): identificador do grupo (ex: workout_call)
name (String): nome legivel do grupo
items (Array de RemoteNotificationItem): lista de objetos contendo:
  id (String, obrigatorio): identificador exato da notificacao esperado pelo codigo
  title (String, obrigatorio, nao pode ser vazio): titulo exibido ao usuario
  messages (Array de Strings, obrigatorio, nao pode ser vazio): variacoes de texto usadas em rotacao anti-repeticao

Regras de formatacao de placeholders nas mensagens:
1. O app formata argumentos com Locale.getDefault() usando String.format().
2. Sinais de porcentagem isolados (ex: 100%) sao escapados automaticamente para %% quando ha placeholders na mensagem.
3. Evite duplicar o mesmo id entre arquivos diferentes (atualmente POST_WORKOUT_CONGRATS aparece em post_workout.json e workout_call.json; como workout_call carrega por ultimo, ele sobrescreve o item em memoria).

IDs esperados por arquivo e placeholders obrigatorios:

Arquivo comeback_missed_days.json:
  COMEBACK_SHORT_ABSENCE: %1$d (dias sem treinar, 3 a 6 dias)
  COMEBACK_WEEK_ABSENCE: %1$d (dias sem treinar, 7 a 13 dias), %2$s (nome do ultimo treino)
  COMEBACK_LONG_ABSENCE: %1$d (dias sem treinar, 14 ou mais dias)

Arquivo in_workout_performance.json:
  IN_WORKOUT_PR: %1$s (carga maxima formatada em kg)
  IN_WORKOUT_HALFWAY: sem placeholders
  IN_WORKOUT_REST_OVERRUN: sem placeholders
  IN_WORKOUT_LAST_EXERCISE: sem placeholders
  IN_WORKOUT_LOAD_PROGRESSION: %1$s (carga atual formatada em kg)

Arquivo muscle_evolution_balance.json:
  EVOLUTION_NEGLECTED_MUSCLE: %1$d (dias sem treinar o musculo), %2$s (nome localizado do musculo)
  EVOLUTION_WORKOUTS_MILESTONE: %1$d (marco de treinos concluidos acumulados)
  EVOLUTION_HEALTH_BENEFIT: %1$s (nome localizado do musculo), %2$s (descricao localizada do beneficio)

Arquivo post_workout.json:
  POST_WORKOUT_CONGRATS: sem placeholders

Arquivo streak_consistency.json:
  STREAK_ACTIVE: %1$d (dias de sequencia atual)
  STREAK_AT_RISK: %1$d (dias de sequencia em risco)
  STREAK_NEW_RECORD: %1$d (novo recorde em dias)
  WEEKLY_GOAL_COMPLETED: sem placeholders

Arquivo workout_call.json:
  WORKOUT_SCHEDULED_TODAY: sem placeholders
  WORKOUT_PREFERRED_TIME: %1$s (nome do treino)
  WORKOUT_QUICK_CALL: %1$d (duracao estimada em minutos)
  WORKOUT_DAY_ONE: sem placeholders
  WORKOUT_OPENED_NO_WORKOUT: sem placeholders
  POST_WORKOUT_CONGRATS: sem placeholders
  POST_WORKOUT_ALL_COMPLETED: %1$d (exercicios concluidos), %2$d (total de exercicios)
  POST_WORKOUT_PARTIAL_COMPLETED: %1$d (exercicios concluidos), %2$d (total de exercicios)
  WORKOUT_ABANDONED: sem placeholders
  GYM_WIFI_ARRIVAL: sem placeholders
  ONE_HOUR_BEFORE_HABITUAL: sem placeholders
  MISSED_MORNING_AFTERNOON: sem placeholders
  MISSED_DAY_NIGHT: sem placeholders

IDs opcionais de agregacao diaria pos-treino (se ausentes no JSON remoto, o app usa POST_WORKOUT_CONGRATS como fallback remoto):
  POST_WORKOUT_CONGRATS_SINGLE_QUICK: %1$d (series concluidas no treino rapido)
  POST_WORKOUT_CONGRATS_MULTI_ALL: %1$d (treinos hoje), %2$d (exercicios concluidos), %3$d (total de exercicios)
  POST_WORKOUT_CONGRATS_MULTI_PARTIAL: %1$d (treinos hoje), %2$d (exercicios concluidos), %3$d (total de exercicios)
  POST_WORKOUT_CONGRATS_MULTI_MIXED: %1$d (treinos hoje), %2$d (exercicios concluidos), %3$d (series rapidas)
  POST_WORKOUT_CONGRATS_MULTI_QUICK: %1$d (treinos rapidos hoje), %2$d (total de series)


3. CATEGORIAS (MUSCULOS PRIMARIOS)

Padrao de link:
PT-BR: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/developer/database/metadata/categories/primary_muscle/pt.json
EN: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/developer/database/metadata/categories/primary_muscle/en.json

Parametros e formato esperado:
Array JSON de Strings (List<String>) contendo os nomes localizados das categorias musculares.


4. NIVEIS DE DIFICULDADE

Padrao de link:
PT-BR: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/developer/database/metadata/levels/pt.json
EN: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/developer/database/metadata/levels/en.json

Parametros e formato esperado:
Objeto JSON (Map<String, String>) onde o app busca exatamente as 3 chaves em portugues abaixo (inclusive no arquivo en.json):
iniciante (String): rotulo traduzido para nivel iniciante
intermediário (String, com acento): rotulo traduzido para nivel intermediario
avançado (String, com acento e cedilha): rotulo traduzido para nivel avancado


5. EXERCICIOS PRE-DEFINIDOS

Padrao de link:
PT-BR: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/dist/exercises_pt.json
EN: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/dist/exercises_en.json

Parametros e formato esperado (Array JSON de objetos RawExercise):
id (String): identificador unico do exercicio
name (String): nome localizado do exercicio
force (String ou null): tipo de forca
level (String ou null): nivel de dificuldade
mechanic (String ou null): mecanica (composto, isolado, etc.)
equipment (String ou null): equipamento utilizado
primaryMuscles (Array de Strings): musculos primarios
secondaryMuscles (Array de Strings): musculos secundarios
instructions (Array de Strings): passos de execucao localizados
category (String ou null): categoria do exercicio
images (Array de Strings): caminhos relativos das imagens concatenados com EXERCISE_IMAGES_BASE_URL


6. TREINOS PRE-DEFINIDOS (SEEDS)

Padrao de link:
PT-BR: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/dist/workouts_pt.json
EN: https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/dist/workouts_en.json

Parametros e formato esperado (Array JSON de objetos RawWorkout):
id (String): identificador do treino
name_key (String): chave de identificacao/seed do treino
category_key (String): chave de categoria do treino
days (Array de Strings): codigos de dias da semana (MON, TUE, WED, THU, FRI, SAT, SUN)
estimated_duration_min (Int): duracao estimada em minutos (padrao 45)
cover_image_url (String): URL da imagem de capa
language (String): idioma do arquivo
exercises (Array de objetos RawWorkoutExercise):
  exercise_id (String): identificador do exercicio
  name (String): nome do exercicio
  category (String): categoria
  level (String): nivel
  primaryMuscles (Array de Strings): musculos primarios
  secondaryMuscles (Array de Strings): musculos secundarios
  equipment (String): equipamento
  mechanic (String): mecanica
  force (String): forca
  instructions (Array de Strings): instrucoes
  images (Array de Strings): caminhos relativos das imagens
  sets (Int): numero de series (padrao 4)
  reps (String): faixa de repeticoes (padrao "10-12")
  weight_kg (Double): carga sugerida em kg no JSON (ignorada pelo app na importacao de seeds, iniciando em 0.0)
  rest_time_seconds (Int): descanso em segundos (padrao 60)
  is_time_based (Boolean): se e baseado em tempo (padrao false)
  time_seconds (Int): duracao em segundos quando is_time_based for true (padrao 0)


7. IMAGENS DE EXERCICIOS

Base URL (sem separacao por idioma):
https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/exercises/

Padrao de montagem:
O app concatena EXERCISE_IMAGES_BASE_URL diretamente com cada item de images retornado em exercises e workouts.
Exemplo: se o campo images contiver "Barbell_Curl/0.jpg", a URL requisitada sera:
https://raw.githubusercontent.com/documentos-utilizados/fitguide-exercises/refs/heads/developer/database/exercises/Barbell_Curl/0.jpg
