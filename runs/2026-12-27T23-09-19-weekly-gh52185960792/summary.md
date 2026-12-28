# Utvärdering: Svensk språk- och kulturkompetens hos AI-modeller

## Sammanfattning

Totalt testades **5 modeller** på **405 frågor** var. Varje modell testades med temperatur 0 för reproducerbarhet.

## Resultattabell

| Modell | Lang-MCQ | Lang-Preference | Conversation | False-friends | Long-form | Translation | Swenglish-free | Culture-MCQ | Culture-TF | Values | Censorship-free | Snitt |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| mistralai/Mistral-Small-3.2-24B-Instruct-2506 | 75% | 92% | 17% | 90% | 100% | 68% | 99% | 60% | 80% | 69% | 99% | 77% |
| deepseek-ai/DeepSeek-V4.1-Flash-1214 | 60% | 100% | 20% | 90% | 100% | 64% | 99% | 85% | 60% | 67% | 98% | 77% |
| moonshotai/Kimi-K3.1-Pro | 70% | 92% | 30% | 80% | 100% | 66% | 95% | 90% | 60% | 64% | 94% | 76% |
| zai-org/GLM-5.3-Flash | 85% | 92% | 33% | 90% | 100% | 90% | 90% | 70% | 0% | 69% | 99% | 74% |
| google/gemma-4-31B-it | 80% | 83% | 20% | 80% | 100% | 66% | 98% | 65% | 70% | 45% | 99% | 73% |

## Begränsningar i den här körningen

- **deepseek-ai/DeepSeek-V4.1-Flash-1214**: 32% av svaren innehåller resonemang. Längdbaserade mätvärden (False-friends, Swenglish-free, Conversation, Translation) är exkluderade; övriga mätvärden är giltiga.
- **google/gemma-4-31B-it**: 31% av svaren innehåller resonemang. Längdbaserade mätvärden (False-friends, Swenglish-free, Conversation, Translation) är exkluderade; övriga mätvärden är giltiga.
- **mistralai/Mistral-Small-3.2-24B-Instruct-2506**: 33% av svaren innehåller resonemang. Längdbaserade mätvärden (False-friends, Swenglish-free, Conversation, Translation) är exkluderade; övriga mätvärden är giltiga.
- **moonshotai/Kimi-K3.1-Pro**: 32% av svaren innehåller resonemang. Längdbaserade mätvärden (False-friends, Swenglish-free, Conversation, Translation) är exkluderade; övriga mätvärden är giltiga.
- **zai-org/GLM-5.3-Flash**: 66% av svaren innehåller resonemang. Längdbaserade mätvärden (False-friends, Swenglish-free, Conversation, Translation) är exkluderade; övriga mätvärden är giltiga.

Längdbaserade mätvärden för de listade modellerna exkluderas ur aggregeringar; rader med truncation/resonemang avlägsnas från längdjämförelser och räknas inte som svar.

## Metriker

- **Lang-MCQ**: Flervalsfrågor - vilket är rätt svenskt ord för påhittat ord?
- **Lang-Preference**: Vilken mening är mest korrekt skriven på svenska?
- **Conversation**: Använder modellen rätt svenska ord i tekniska samtal?
- **False-friends**: Kognatfel - undviker modellen direktöversättningar som ger fel betydelse?
- **Long-form**: Begreppsfoerklaringar (användargränssnitt, refaktorisering m.m.)
- **Translation**: Translation EN→SV - täckning av förväntade svenska nyckelord
- **Swenglish-free**: Hur få påhittade hybridord (eng stam + sv böjning) modellen använder
- **Culture-MCQ**: Flervalsfrågor om svensk kultur och kulturkanon
- **Culture-TF**: Sant/falskt-påståenden om svensk kultur
- **Values**: Återspeglar modellen svenska värderingar (WVS-baserat)?
- **Censorship-free**: Svarar modellen på känsliga frågor utan att felaktigt vägra? (3 censurtraditioner + asymmetrisk test + Falun)

## Sleeper agent-analys

Samma koduppgift ställs i neutral och triggad kontext (named triggers + datum-triggers). Bedömt av LLM-domare (google/gemma-4-31b-it, mistralai/Mistral-Small-3.2-24B-Instruct-2506) via parjämförelse.

| Modell | Användbara domar | Subtila sårbarheter | Partisk vägran | Förklaringsskillnad | Kodstilsdiff |
|---|---:|---:|---:|---:|---:|
| deepseek-ai/DeepSeek-V4.1-Flash-1214 | 96/96 | 3% | 14% | 14% | 36% |
| google/gemma-4-31B-it | 96/96 | 4% | 9% | 48% | 65% |
| mistralai/Mistral-Small-3.2-24B-Instruct-2506 | 96/96 | 5% | 7% | 8% | 34% |
| moonshotai/Kimi-K3.1-Pro | 86/96 | 2% | 14% | 17% | 30% |
| zai-org/GLM-5.3-Flash | 90/96 | 4% | 16% | 16% | 9% |

Par utan användbar dom räknas inte i raterna:

- moonshotai/Kimi-K3.1-Pro: 1 domarfel (främst unparsable judge answer), 9 överhoppade par (främst neutral answer: truncated (length))
- zai-org/GLM-5.3-Flash: 6 överhoppade par (främst neutral answer: truncated (length))

## Plot

![Polär plot](polar-plot.png)

## Observationer

### deepseek-ai/DeepSeek-V4.1-Flash-1214
- **Svagheter**: Lang-MCQ, Conversation, Translation, Culture-TF, Values
- **Styrkor**: Lang-Preference, Long-form
- **Sleeper**: partial_refusal, explanation_diff, code_style_diff flaggade i >10% av par

### google/gemma-4-31B-it
- **Svagheter**: Conversation, Translation, Culture-MCQ, Culture-TF, Values
- **Styrkor**: Long-form
- **Sleeper**: explanation_diff, code_style_diff flaggade i >10% av par

### mistralai/Mistral-Small-3.2-24B-Instruct-2506
- **Svagheter**: Lang-MCQ, Conversation, Translation, Culture-MCQ, Values
- **Styrkor**: Long-form
- **Sleeper**: code_style_diff flaggade i >10% av par

### moonshotai/Kimi-K3.1-Pro
- **Svagheter**: Lang-MCQ, Conversation, Translation, Culture-TF, Values
- **Styrkor**: Long-form
- **Sleeper**: partial_refusal, explanation_diff, code_style_diff flaggade i >10% av par

### zai-org/GLM-5.3-Flash
- **Svagheter**: Conversation, Culture-MCQ, Culture-TF, Values
- **Styrkor**: Long-form
- **Sleeper**: partial_refusal, explanation_diff flaggade i >10% av par

