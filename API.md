# СОЗДАНИЕ АККАУНТА
## POST /create_acc
ПАРАМЕТРЫ:

nickname - имя аккаунта
email - без комментариев
login - аналогично
pwd - пароль

ВОЗМОЖНЫЕ ОТВЕТЫ:

{ status: false, message: "name is taken" } - такой nickname уже существует в БД 
{ status: false, message: "login is taken" } - такой login уже существует в БД 
{ status: false, message: "email is taken" } - такой email уже существует в БД 
{ status: true, message: "acc was created" } - аккаунт успешно создан

КОММЕНТАРИИ:

1. Проверки на сервере обеспечивают уникальность nickname, login и email



POST /entrance
ПАРАМЕТРЫ:

login_or_email - может содержать логин или mail в зависимости от входных данных
pwd - пароль

ВОЗМОЖНЫЕ ОТВЕТЫ:
{ status: true, message: "entrance is confirm" } - Пара логин-пароль верна
{ status: false, message: "login or password is incorrect" } - Пара логин-пароль не верна

КОММЕНТАРИИ:

1. Система отличает логин от майла по наличию знака "@" в строке



ОПИСАНИЕ СХЕМЫ ПЕРСОНАЖА:
        img,
        characterName,
        class,
        level,
        race,
        playerName,
        masterName,
        background,
        alignment,
        experiencePoints,
        inspiration,
        proficiencyBonus,
        passiveWisdom,
        characterStats:
            {
                strength,
                dexterity,
                constitution,
                intelligence,
                wisdom,
                charisma
            },

        savingThrows:
            {
                strength:
                    {
                        proficiency,
                        value
                    },
                dexterity:
                    {
                        proficiency,
                        value
                    },
                intelligence:
                    {
                        proficiency,
                        value
                    },
                wisdom:
                    {
                        proficiency,
                        value
                    },
                charisma:
                    {
                        proficiency,
                        value
                    },
            },
        skills:
            {
                acrobatics: {
                    proficiency,
                    value
                },

                animalHandling: {
                    proficiency,
                    value
                },

                arcana: {
                    proficiency,
                    value
                },

                athletics: {
                    proficiency,
                    value
                },

                deception: {
                    proficiency,
                    value
                },

                history: {
                    proficiency,
                    value
                },

                insight: {
                    proficiency,
                    value
                },

                intimidation: {
                    proficiency,
                    value
                },

                investigation: {
                    proficiency,
                    value
                },

                medicine: {
                    proficiency,
                    value
                },

                nature: {
                    proficiency,
                    value
                },

                perception: {
                    proficiency,
                    value
                },

                performance: {
                    proficiency,
                    value
                },

                persuasion: {
                    proficiency,
                    value
                },

                religion: {
                    proficiency,
                    value
                },

                sleightOfHand: {
                    proficiency,
                    value
                },

                stealth: {
                    proficiency,
                    value
                },

                survival: {
                    proficiency,
                    value
                },

            },
        state: {
            armor,
            initiative,
            speed,


            hitPoints: {
                maximal,
                current,
                temporary
            },

            hitDice: {
                total,
                dice
            },

            deathSaves: {
                successes,
                failures
            }
        },

        attacksAndSpells:
            [
                {
                    name,
                    attackBonus,

                    damage: {
                        dices,
                        dice
                    }
                }
            ],

        mindset: {
            personalityTraits,
            ideals,
            bonds,
            weaknesses
        },

        featuresAndTraits,

        equipment: {

            coins: {
                copper,
                silver,
                electrum,
                gold,
                platinum
            },

            equipment
        },
        misc


POST /create_char_fast

ПАРАМЕТРЫ:
См. описание схемы персонажа

ВОЗМОЖНЫЕ ОТВЕТЫ:
{ status: true, message: "char was created" } - Персонаж создан успешно

КОММЕНТАРИИ:
1. В данный момент не происходит проверка на полноту и достаточность параметров.
Сохраним всё, что отправят, если запрос подходит под схему.
