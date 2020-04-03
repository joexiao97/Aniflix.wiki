```javascript# 
{
    entities: {
        movies: {
            1: {
                id: 1,
                title: "Kimetsu No Yaiba",
                description: Fighting Demons to protect and save his sister,
                release_date: 04/06/2019,
                genres: ["action", "adventure", "fantasy", "comedy"],
                rating: 10.0,
                cast_characters: ["Kamado, Tanjirou", "Kamado, Nezuko", "Agatsuma, Zenitsu", "Hashibira, Inosuke"]
                type: "Tv series",
                runtime: 22 (minutes per episode)
            },
            2: {
                id: 2,
                title: "Hunter x Hunter (2011)",
                description: Gon Journeys to find his father,
                release_date: 10/02/2011,
                genres: ["action", "adventure", "fantasy", "comedy"],
                rating: 10.0,
                cast/characters: ["Freecss, Gon", "Zoldyck, Killua", "Morow, Hisoka", "Paladiknight, Leorio"]
                type: "Tv series",
                runtime: 22 (minutes per episode)
            },
            my list: {
            1: {
                id: 1,
                movies_id: [1,2,52,80],
                user_profile_id:
            },
            2: {
                id: 2,
                movies_id: [1,32,50],
            },
            3: {
                id: 3,
                movies_id: [2],
            }

        },
    ui : {
        loading : false,
        modal : "login_modal",
        ...,
    },
    session : {
      currentUser : 2,
    },
    errors: {
      posts: [...],
      session: [...],
      ...,
    },
}