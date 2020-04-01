```javascript# 
{
    entities: {
        movies: {
            1: {
                id: 1,
                title: "Kimetsu No Yaiba",
                description: Fighting Demons to protect and save his sister,
                year: 04/06/2019,
                genres: ["action", "adventure", "fantasy", "comedy"],
                video_link: ,
                rating: 10.0,
                cast/characters: ["Kamado, Tanjirou", "Kamado, Nezuko", "Agatsuma, Zenitsu", "Hashibira, Inosuke"]
                type: "Tv series",
                runtime: 22 (minutes per episode)
            },
            2: {
                id: 2,
                title: "Hunter x Hunter (2011)",
                description: Gon Journeys to find his father,
                year: 10,02,2011,
                genres: ["action", "adventure", "fantasy", "comedy"],
                video_link: ,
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
                user_profile_id:
            },
            3: {
                id: 3,
                movies_id: [2],
                user_profile_id:
            }

        },
    ui : {
        loading : false,
        modal : "modal1",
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