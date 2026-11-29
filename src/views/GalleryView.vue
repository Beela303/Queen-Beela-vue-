<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

// Reactive state
const selectedCategory = ref('All');
const searchQuery = ref('');
const activePhoto = ref(null);
const categoriesTab = ref(false)

//238
const photos = ref([
    {
        id: 1,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/phone_on_a_desk.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Phone on a Desk'
    },
    {
        id: 2,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/silver_haired_lady_without_stars.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'silver haired lady without stars'
    },
    {
        id: 3,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/silver_haired_lady_with_stars.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'silver haired lady with stars'
    },
    {
        id: 4,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/fashionista_in_a_museum_pink_frame_black_bg.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Fashionista in a museum (Pink frame, Black BG)'
    },
    {
        id: 5,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/fashionista_in_a_museum_pink_frame_white_bg.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Fashionista in a museum (Pink frame, White BG)'
    },
    {
        id: 6,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/fashionista_in_a_museum_blue_frame_black_bg.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Fashionista in a museum (Blue frame, Black BG)'
    },
    {
        id: 7,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/fashionista_in_a_museum_blue_frame_white_bg.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Fashionista in a museum (Blue frame, White BG)'
    },
    {
        id: 8,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/fashionista_in_a_museum_white_bg.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Fashionista in a museum (White BG)'
    },
    {
        id: 9,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/brown_aesthetic.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Brown Aesthetic'
    },
    /*{
        id: 10,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/Into_the_illusion_of_the_mirror.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Into the illusion of the mirror'
    },*/
    {
        id: 11,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/seeking_through_the_abyss.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Seeking through the abyss'
    },
    {
        id: 12,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/below_the_ocean_1.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Below the ocean'
    },
    {
        id: 13,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/archer_in_the_forest.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Archer in the forest'
    },
    /*{
        id: 14,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/into_the_illusion_of_the_mirror.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Into the illusion of the mirror'
    },*/
    {
        id: 15,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/below_the_interspace_of_stars_and_clouds.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Below the interspace of stars and clouds'
    },
    {
        id: 16,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/calm_ambience.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Calm ambience'
    },
    {
        id: 17,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/galactic_ocean_of_dreams.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Galactic ocean of dreams'
    },
    {
        id: 18,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/hall_of_mirage_border.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Hall of mirage (border)'
    },
    {
        id: 19,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/hall_of_mirage.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Hall of mirage'
    },
    {
        id: 20,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/the_city_starry_sky_night.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: "The city's starry sky (night)"
    },
    {
        id: 21,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/the_city_starry_sky_day.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: "The city's starry sky (day)"
    },
    {
        id: 22,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/lady_in_an_illusion_1.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Lady in an illusion 1'
    },
    {
        id: 23,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/lady_in_an_illusion_2.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Lady in an illusion 2'
    },
    /*{
        id: 24,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_05.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Gown'
    },*/
    {
        id: 25,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_06.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Gown'
    },
    {
        id: 26,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_07.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Woman'
    },
    /*{
        id: 27,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_08.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Woman'
    },*/
    /*{
        id: 28,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_09.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Men'
    },*/
    {
        id: 29,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_10.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Men'
    },
    {
        id: 30,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_11.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Man sitting'
    },
    {
        id: 31,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_12.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Man sitting'
    },
    {
        id: 32,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_13.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Man sitting'
    },
    /*{
        id: 33,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_14.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Traditional art'
    },
    {
        id: 34,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_15.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Woman'
    },*/
    {
        id: 35,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_16.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Camera on Flowers'
    },
    /*{
        id: 38,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_17.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Traditional art'
    },*/
    {
        id: 39,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_18.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Traditional art'
    },
    {
        id: 40,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_19.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Traditional art'
    },
    {
        id: 41,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_20.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Apple'
    },
    /*{
        id: 42,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_21.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Apple'
    },*/
    {
        id: 43,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_22.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Man'
    },
    /*{
        id: 44,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_23.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Man'
    },*/
    {
        id: 45,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_24.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Man'
    },
    /*{
        id: 46,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_25.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Cherries (sketch)'
    },*/
    {
        id: 47,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_26.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Cherries'
    },
    {
        id: 48,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_26.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Cherries'
    },
    {
        id: 49,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_27.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Basket of Fruits'
    },
    {
        id: 50,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_28.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: 'Basket of Fruits'
    },
    {
        id: 51,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/amulet_of_avalor.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Amulet of Avalor'
    },
    {
        id: 52,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/sculpture_1_digital.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Sculpture'
    },
    {
        id: 53,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/The_guardians_portal.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: "The Guardian's Portal"
    },
    {
        id: 54,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/The_guardians_portal_cropped_1.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: "The Guardian's Portal cropped"
    },
    {
        id: 55,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/The_guardians_portal_cropped_2.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: "The Guardian's Portal cropped"
    },
    {
        id: 55,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/The_guardians_portal_cropped_3.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: "The Guardian's Portal cropped"
    },
    {
        id: 56,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/The_guardians_portal_cropped_4.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: "The Guardian's Portal cropped"
    },
    {
        id: 57,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_32.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Lamp"
    },
    {
        id: 58,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_34.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Pawn and Lamp"
    },
    {
        id: 59,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_35.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Shapes"
    },
    {
        id: 60,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_43.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Lady"
    },
    {
        id: 61,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_44.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Lady"
    },
    {
        id: 62,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_45.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "A lady and a man"
    },
    {
        id: 63,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_46.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Side profile of a man"
    },
    {
        id: 64,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_49.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Hooded figure, lady, bag and flower"
    },
    {
        id: 65,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_50.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Hooded figure"
    },
    {
        id: 66,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_51.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Lady with Camera"
    },
    {
        id: 67,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_52.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Lady with Camera's dress"
    },
    {
        id: 68,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_53.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Bag"
    },
    {
        id: 69,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_54.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Bag and Dress"
    },
    {
        id: 70,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_55.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Hooded figure and lady with camera (cropped)"
    },
    {
        id: 71,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_57.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Lady"
    },
    {
        id: 72,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_58.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Collection"
    },
    {
        id: 73,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_59.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Nose"
    },
    {
        id: 74,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_60.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Man"
    },
    {
        id: 75,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_61.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Woman"
    },
    {
        id: 76,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_62.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Woman"
    },
    {
        id: 77,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_63.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Woman"
    },
    {
        id: 78,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_64.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Man"
    },
    {
        id: 79,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_65.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Woman"
    },
    {
        id: 80,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_66.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Scenery (Mountains & Water)"
    },
    {
        id: 81,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_68.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Scenery (Mountains & Water) - cropped"
    },
    {
        id: 82,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_69.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Scenery (Mountains & Water) - cropped"
    },
    {
        id: 83,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_70.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Scenery (Mountains & Water) - cropped"
    },
    {
        id: 84,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_72.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "The Moon"
    },
    {
        id: 85,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_80.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Still life (Jar & Fruits)"
    },
    {
        id: 86,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_81.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Still life (Jar & Fruits) - cropped"
    },
    {
        id: 87,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/trad_85.webp', import.meta.url).href,
        categories: ['Traditional Art', 'Art'],
        title: "Sketches"
    },
    {
        id: 36,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/purplish_bliss.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Purplish bliss'
    },
    {
        id: 37,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/purplish_bliss_cropped_1.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Purplish bliss - (cropped)'
    },
    {
        id: 88,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/purplish_bliss_cropped_2.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Purplish bliss - (cropped)'
    },
    {
        id: 89,
        type: 'image',
        url: new URL('../assets/My Art/artwork_copyright/purplish_bliss_cropped_3.webp', import.meta.url).href,
        categories: ['Digital Art', 'Art'],
        title: 'Purplish bliss - (cropped)'
    },

    // MY PICTURES

    /*{
        id: 88,
        type: 'image',
        url: new URL('../assets/My pictures/2025_1.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'Korean Film Festival (2025)'
    },
    {
        id: 89,
        type: 'image',
        url: new URL('../assets/My pictures/2025_2.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My Picture (2025)'
    },
    {
        id: 90,
        type: 'image',
        url: new URL('../assets/My pictures/2025_3.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My Picture (2025)'
    },*/
    {
        id: 91,
        type: 'image',
        url: new URL('../assets/My pictures/2025_4.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2025)'
    },
    /*{
        id: 92,
        type: 'image',
        url: new URL('../assets/My pictures/2025_5.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2025)'
    },
    {
        id: 93,
        type: 'image',
        url: new URL('../assets/My pictures/2025_6.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2025)'
    },
    {
        id: 94,
        type: 'image',
        url: new URL('../assets/My pictures/2025_7.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2025)'
    },*/
    {
        id: 95,
        type: 'image',
        url: new URL('../assets/My pictures/2025_8.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2025)'
    },
    {
        id: 96,
        type: 'image',
        url: new URL('../assets/My pictures/2025_9.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2025)'
    },
    /*{
        id: 97,
        type: 'image',
        url: new URL('../assets/My pictures/2025_10.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2025)'
    },*/
    {
        id: 98,
        type: 'image',
        url: new URL('../assets/My pictures/2026_1.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 99,
        type: 'image',
        url: new URL('../assets/My pictures/2026_2.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 100,
        type: 'image',
        url: new URL('../assets/My pictures/2026_3.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    /*{
        id: 101,
        type: 'image',
        url: new URL('../assets/My pictures/2026_4.jpeg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 102,
        type: 'image',
        url: new URL('../assets/My pictures/2026_5.jpeg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },*/
    {
        id: 103,
        type: 'image',
        url: new URL('../assets/My pictures/2026_6.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 104,
        type: 'image',
        url: new URL('../assets/My pictures/2026_7.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    /*{
        id: 105,
        type: 'image',
        url: new URL('../assets/My pictures/2026_8.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },*/
    {
        id: 106,
        type: 'image',
        url: new URL('../assets/My pictures/2026_9.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    /*{
        id: 107,
        type: 'image',
        url: new URL('../assets/My pictures/2026_10.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },*/
    {
        id: 108,
        type: 'image',
        url: new URL('../assets/My pictures/2026_11.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 109,
        type: 'image',
        url: new URL('../assets/My pictures/2026_12.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    /*{
        id: 110,
        type: 'image',
        url: new URL('../assets/My pictures/2026_13.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },*/
    {
        id: 111,
        type: 'image',
        url: new URL('../assets/My pictures/2026_14.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    /*{
        id: 112,
        type: 'image',
        url: new URL('../assets/My pictures/2026_15.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },*/
    /*{
        id: 113,
        type: 'image',
        url: new URL('../assets/My pictures/2026_16.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },*/
    {
        id: 114,
        type: 'image',
        url: new URL('../assets/My pictures/2026_17.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 115,
        type: 'image',
        url: new URL('../assets/My pictures/2026_18.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 116,
        type: 'image',
        url: new URL('../assets/My pictures/2026_19.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 117,
        type: 'image',
        url: new URL('../assets/My pictures/2026_20.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },
    {
        id: 118,
        type: 'image',
        url: new URL('../assets/My pictures/2026_21.jpg', import.meta.url).href,
        categories: 'Me',
        title: 'My picture (2026)'
    },

    // PODCAST

    {
        id: 119,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/undiscussed_with_nabila.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila'
    },
    {
        id: 120,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_card_playing.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila playing card'
    },
    {
        id: 121,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/undiscussed_with_nabila.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila'
    },
    {
        id: 122,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_card1.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Card'
    },
    {
        id: 123,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep1.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 1'
    },
    {
        id: 124,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep2.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 2'
    },
    {
        id: 125,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep3.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 2'
    },
    {
        id: 126,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep3.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 3'
    },
    {
        id: 127,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep4.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 4'
    },
    {
        id: 128,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep5.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 5'
    },
    {
        id: 129,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep6.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 6'
    },
    {
        id: 130,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep7.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 7'
    },
    {
        id: 131,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep8.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 8'
    },
    {
        id: 132,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep9.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 9'
    },
    {
        id: 133,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep10.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 10'
    },
    {
        id: 134,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep11.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 11'
    },
    {
        id: 135,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep12.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 12'
    },
    {
        id: 136,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep13.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 13'
    },
    {
        id: 137,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep14.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 14'
    },
    {
        id: 138,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep15.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 15'
    },
    {
        id: 139,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep16.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 16'
    },
    {
        id: 140,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep17.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 17'
    },
    {
        id: 141,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep18.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 18'
    },
    {
        id: 142,
        type: 'image',
        url: new URL('../assets/Undiscussed With Nabila/uwn_ep19.webp', import.meta.url).href,
        categories: 'Podcast',
        title: 'Undiscussed With Nabila Episode 19'
    },

    //MY POEMS
    {
        id: 143,
        type: 'image',
        url: new URL('../assets/My poems/1_the_veil_sought.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The veil sought'
    },
    {
        id: 144,
        type: 'image',
        url: new URL('../assets/My poems/2_parallel_forces_within.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Parallel Forces Within'
    },
    {
        id: 145,
        type: 'image',
        url: new URL('../assets/My poems/3_acceptance.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Acceptance'
    },
    {
        id: 146,
        type: 'image',
        url: new URL('../assets/My poems/4_hope.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Hope'
    },
    {
        id: 147,
        type: 'image',
        url: new URL('../assets/My poems/5_amnesia.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Amnesia'
    },
    {
        id: 148,
        type: 'image',
        url: new URL('../assets/My poems/6_know_thy_self.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Know Thy Self'
    },
    {
        id: 149,
        type: 'image',
        url: new URL('../assets/My poems/7_hidden_within.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Hidden Within'
    },
    {
        id: 150,
        type: 'image',
        url: new URL('../assets/My poems/8_be_still_and_know.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Be Still and Know'
    },
    {
        id: 151,
        type: 'image',
        url: new URL('../assets/My poems/9_gloomy_sun.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Gloomy Sun'
    },
    {
        id: 152,
        type: 'image',
        url: new URL('../assets/My poems/10_after_all_this_time.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'After All This Time'
    },
    {
        id: 153,
        type: 'image',
        url: new URL('../assets/My poems/11_beauty_and_danger_is_a_blissful_cooperation.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Beauty and Danger is a blissful cooperation'
    },
    {
        id: 154,
        type: 'image',
        url: new URL('../assets/My poems/12_the_reflection_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The reflection #1'
    },
    {
        id: 155,
        type: 'image',
        url: new URL('../assets/My poems/12_the_reflection_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The reflection #2'
    },
    {
        id: 156,
        type: 'image',
        url: new URL('../assets/My poems/13_the_search_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The search #1'
    },
    {
        id: 157,
        type: 'image',
        url: new URL('../assets/My poems/13_the_search_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The search #2'
    },
    {
        id: 158,
        type: 'image',
        url: new URL('../assets/My poems/13_the_search_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The search #3'
    },
    {
        id: 159,
        type: 'image',
        url: new URL('../assets/My poems/14_trauma_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Trauma #1'
    },
    {
        id: 160,
        type: 'image',
        url: new URL('../assets/My poems/14_trauma_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Trauma #2'
    },
    {
        id: 161,
        type: 'image',
        url: new URL('../assets/My poems/14_trauma_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Trauma #3'
    },
    {
        id: 162,
        type: 'image',
        url: new URL('../assets/My poems/14_trauma_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Trauma #4'
    },
    {
        id: 163,
        type: 'image',
        url: new URL('../assets/My poems/15_threads_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Threads #1'
    },
    {
        id: 164,
        type: 'image',
        url: new URL('../assets/My poems/15_threads_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Threads #2'
    },
    {
        id: 165,
        type: 'image',
        url: new URL('../assets/My poems/15_threads_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Threads #3'
    },
    {
        id: 166,
        type: 'image',
        url: new URL('../assets/My poems/16_non_existence_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Non-existence #1'
    },
    {
        id: 167,
        type: 'image',
        url: new URL('../assets/My poems/16_non_existence_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Non-existence #2'
    },
    {
        id: 168,
        type: 'image',
        url: new URL('../assets/My poems/16_non_existence_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Non-existence #3'
    },
    {
        id: 169,
        type: 'image',
        url: new URL('../assets/My poems/16_non_existence_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Non-existence #4'
    },
    {
        id: 170,
        type: 'image',
        url: new URL('../assets/My poems/17_a_little_thought.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'A little thought'
    },
    {
        id: 171,
        type: 'image',
        url: new URL('../assets/My poems/18_on_this_birthday_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'On this Birthday #1'
    },
    {
        id: 172,
        type: 'image',
        url: new URL('../assets/My poems/18_on_this_birthday_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'On this Birthday #2'
    },
    {
        id: 173,
        type: 'image',
        url: new URL('../assets/My poems/19_i_thought_you_didnt_mean_it_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: "I thought you didn't mean it #1"
    },
    {
        id: 174,
        type: 'image',
        url: new URL('../assets/My poems/19_i_thought_you_didnt_mean_it_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: "I thought you didn't mean it #2"
    },
    {
        id: 175,
        type: 'image',
        url: new URL('../assets/My poems/20_another_year.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Another Year'
    },
    {
        id: 176,
        type: 'image',
        url: new URL('../assets/My poems/21_black_on_white_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Black on White #1'
    },
    {
        id: 177,
        type: 'image',
        url: new URL('../assets/My poems/21_black_on_white_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Black on White #2'
    },
    {
        id: 178,
        type: 'image',
        url: new URL('../assets/My poems/22_so_far_yet_so_close_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'So far yet so close #1'
    },
    {
        id: 179,
        type: 'image',
        url: new URL('../assets/My poems/22_so_far_yet_so_close_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'So far yet so close #2'
    },
    {
        id: 180,
        type: 'image',
        url: new URL('../assets/My poems/23_act_of_solace.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Act of Solace'
    },
    {
        id: 181,
        type: 'image',
        url: new URL('../assets/My poems/24_boundless_world.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Boundless World'
    },
    {
        id: 182,
        type: 'image',
        url: new URL('../assets/My poems/25_boundless_heart.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Boundless Heart'
    },
    {
        id: 183,
        type: 'image',
        url: new URL('../assets/My poems/26_starless_night_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Starless Night #1'
    },
    {
        id: 184,
        type: 'image',
        url: new URL('../assets/My poems/26_starless_night_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Starless Night #2'
    },
    {
        id: 185,
        type: 'image',
        url: new URL('../assets/My poems/27_life_just_happens_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Life just happens #1'
    },
    {
        id: 186,
        type: 'image',
        url: new URL('../assets/My poems/27_life_just_happens_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Life just happens #2'
    },
    {
        id: 187,
        type: 'image',
        url: new URL('../assets/My poems/28_looking_through.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Looking through'
    },
    {
        id: 188,
        type: 'image',
        url: new URL('../assets/My poems/29_unseen_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Unseen #1'
    },
    {
        id: 189,
        type: 'image',
        url: new URL('../assets/My poems/29_unseen_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Unseen #2'
    },
    {
        id: 190,
        type: 'image',
        url: new URL('../assets/My poems/29_unseen_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Unseen #3'
    },
    {
        id: 191,
        type: 'image',
        url: new URL('../assets/My poems/30_happiness_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Happiness #1'
    },
    {
        id: 192,
        type: 'image',
        url: new URL('../assets/My poems/30_happiness_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Happiness #2'
    },
    {
        id: 193,
        type: 'image',
        url: new URL('../assets/My poems/30_happiness_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Happiness #3'
    },
    {
        id: 194,
        type: 'image',
        url: new URL('../assets/My poems/31_hope_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Hope #1'
    },
    {
        id: 195,
        type: 'image',
        url: new URL('../assets/My poems/31_hope_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Hope #2'
    },
    {
        id: 196,
        type: 'image',
        url: new URL('../assets/My poems/31_hope_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Hope #3'
    },
    {
        id: 197,
        type: 'image',
        url: new URL('../assets/My poems/31_hope_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Hope #4'
    },
    {
        id: 198,
        type: 'image',
        url: new URL('../assets/My poems/32_the_rain_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The rain #1'
    },
    {
        id: 199,
        type: 'image',
        url: new URL('../assets/My poems/32_the_rain_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'The rain #2'
    },
    {
        id: 200,
        type: 'image',
        url: new URL('../assets/My poems/33_this_is_exhausting_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'This is exhausting #1'
    },
    {
        id: 201,
        type: 'image',
        url: new URL('../assets/My poems/33_this_is_exhausting_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'This is exhausting #2'
    },
    {
        id: 202,
        type: 'image',
        url: new URL('../assets/My poems/33_this_is_exhausting_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'This is exhausting #3'
    },
    {
        id: 203,
        type: 'image',
        url: new URL('../assets/My poems/33_this_is_exhausting_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'This is exhausting #4'
    },
    {
        id: 204,
        type: 'image',
        url: new URL('../assets/My poems/34_childhood_rage_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Childhood Rage #1'
    },
    {
        id: 205,
        type: 'image',
        url: new URL('../assets/My poems/34_childhood_rage_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Childhood Rage #2'
    },
    {
        id: 206,
        type: 'image',
        url: new URL('../assets/My poems/34_childhood_rage_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Childhood Rage #3'
    },
    {
        id: 207,
        type: 'image',
        url: new URL('../assets/My poems/34_childhood_rage_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Childhood Rage #4'
    },
    {
        id: 208,
        type: 'image',
        url: new URL('../assets/My poems/35_ethereal_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Ethereal #1'
    },
    {
        id: 209,
        type: 'image',
        url: new URL('../assets/My poems/35_ethereal_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Ethereal #2'
    },
    {
        id: 210,
        type: 'image',
        url: new URL('../assets/My poems/35_ethereal_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Ethereal #3'
    },
    {
        id: 211,
        type: 'image',
        url: new URL('../assets/My poems/35_ethereal_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Ethereal #4'
    },
    {
        id: 212,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #1'
    },
    {
        id: 213,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #2'
    },
    {
        id: 214,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #3'
    },
    {
        id: 215,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #4'
    },
    {
        id: 216,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_5.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #5'
    },
    {
        id: 217,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_6.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #6'
    },
    {
        id: 218,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_7.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #7'
    },
    {
        id: 219,
        type: 'image',
        url: new URL('../assets/My poems/36_passion_8.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Passion #8'
    },
    {
        id: 220,
        type: 'image',
        url: new URL('../assets/My poems/37_creation_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Creation #1'
    },
    {
        id: 221,
        type: 'image',
        url: new URL('../assets/My poems/37_creation_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Creation #2'
    },
    {
        id: 222,
        type: 'image',
        url: new URL('../assets/My poems/37_creation_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Creation #3'
    },
    {
        id: 223,
        type: 'image',
        url: new URL('../assets/My poems/37_creation_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Creation #4'
    },
    {
        id: 224,
        type: 'image',
        url: new URL('../assets/My poems/38_must_they_die_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Must they die #1'
    },
    {
        id: 225,
        type: 'image',
        url: new URL('../assets/My poems/38_must_they_die_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Must they die #2'
    },
    {
        id: 226,
        type: 'image',
        url: new URL('../assets/My poems/38_must_they_die_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Must they die #3'
    },
    {
        id: 227,
        type: 'image',
        url: new URL('../assets/My poems/39_choices_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Choices #1'
    },
    {
        id: 228,
        type: 'image',
        url: new URL('../assets/My poems/39_choices_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Choices #2'
    },
    {
        id: 229,
        type: 'image',
        url: new URL('../assets/My poems/39_choices_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Choices #3'
    },
    {
        id: 230,
        type: 'image',
        url: new URL('../assets/My poems/39_choices_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Choices #4'
    },
    {
        id: 231,
        type: 'image',
        url: new URL('../assets/My poems/40_karma_1.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Karma #1'
    },
    {
        id: 232,
        type: 'image',
        url: new URL('../assets/My poems/40_karma_2.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Karma #2'
    },
    {
        id: 233,
        type: 'image',
        url: new URL('../assets/My poems/40_karma_3.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Karma #3'
    },
    {
        id: 234,
        type: 'image',
        url: new URL('../assets/My poems/40_karma_4.webp', import.meta.url).href,
        categories: 'Poems',
        title: 'Karma #4'
    },

    // VIDEOS
    {
        id: 235,
        type: 'video',
        url: new URL('../assets/Undiscussed With Nabila/uwn_trailer.mp4', import.meta.url).href,
        categories: ['video', 'Podcast'],
        title: 'Trailer'
    },
    {
        id: 236,
        type: 'video',
        url: new URL('../assets/My Videos/2026_video_1.mp4', import.meta.url).href,
        categories: ['video', 'Me'],
        title: 'video'
    },
]);

// Track randomized display order
const randomizedPhotos = ref([]);

// True Fisher-Yates Random Shuffle algorithm
const shufflePhotos = () => {
    const arr = [...photos.value];
    for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
    }
    randomizedPhotos.value = arr;
};

const categoriesList = computed(() => {
    const allCats = photos.value.flatMap(p => p.categories || []);
    return ['All', ...new Set(allCats)];
});

// Filter Process applied directly onto the randomized array list
const filteredPhotos = computed(() => {
    return randomizedPhotos.value.filter(photo => {
        const matchesCategory = selectedCategory.value === 'All' ||
            (photo.categories && photo.categories.includes(selectedCategory.value));

        const matchesSearch = photo.title.toLowerCase().includes(searchQuery.value.toLowerCase());

        return matchesCategory && matchesSearch;
    });
});

// Modal and Navigation Logic
const openModal = (photo) => {
    activePhoto.value = photo;
};

const closeModal = () => {
    activePhoto.value = null;
};

const navigatePhoto = (direction) => {
    if (!activePhoto.value) return;

    const currentIndex = filteredPhotos.value.findIndex(p => p.id === activePhoto.value.id);
    let nextIndex = currentIndex + direction;
    // Infinite carousel wrap-around rules
    if (nextIndex >= filteredPhotos.value.length) nextIndex = 0;
    if (nextIndex < 0) nextIndex = filteredPhotos.value.length - 1;

    activePhoto.value = filteredPhotos.value[nextIndex];
};

// Keyboard Accessibility listener (Arrow keys left/right & Escape key close)
const handleKeyDown = (e) => {
    if (!activePhoto.value) return;
    if (e.key === 'ArrowRight') navigatePhoto(1);
    if (e.key === 'ArrowLeft') navigatePhoto(-1);
    if (e.key === 'Escape') closeModal();
};

// Shuffle arrays right when the component loads onto screen
onMounted(() => {
    shufflePhotos();
    window.addEventListener('keydown', handleKeyDown);
});
onUnmounted(() => window.removeEventListener('keydown', handleKeyDown));
</script>

<template>
    <h1 id="gallery-title">Gallery</h1>

    <div class="gallery-container">
        <!-- Search Bar -->
        <div class="search-container">
            <input v-model="searchQuery" type="text" placeholder="Search photos or videos by title..."
                class="search-bar" />
        </div>

        <div id="categories-div-arrow">
            <p>Categories</p>

            <button id="button-open-close" @click="categoriesTab = !categoriesTab" type="button">
                <i :class="['fas', categoriesTab ? 'fa-chevron-up' : 'fa-chevron-down']"></i>
            </button>
        </div>

        <!-- Category Tabs -->
        <div class="tabs" v-if="categoriesTab">
            <button v-for="cat in categoriesList" :key="cat" :class="{ active: selectedCategory === cat }"
                @click="selectedCategory = cat">
                {{ cat }}
            </button>
        </div>

        <!-- Full-Screen Modal with Navigation -->
        <div v-if="activePhoto" class="modal-overlay" @click="closeModal">
            <button class="nav-btn prev-btn" @click.stop="navigatePhoto(-1)">‹</button>

            <div class="modal-content" @click.stop>
                <button class="close-btn" @click="closeModal">×</button>

                <!-- Large Image Mode -->
                <img v-if="activePhoto.type === 'image'" :src="activePhoto.url" :alt="activePhoto.title" />

                <!-- Large Video Player Mode -->
                <video v-else-if="activePhoto.type === 'video'" :src="activePhoto.url" controls autoplay
                    class="modal-video-player">
                    <div class="play-overlay">
                        <span class="play-icon">▶</span>
                    </div>
                </video>

                <h2>{{ activePhoto.title }}</h2>
                <div class="modal-tags">
                    <span v-for="tag in activePhoto.categories" :key="tag" class="tag-badge">
                        {{ tag }}
                    </span>
                </div>
            </div>

            <button class="nav-btn next-btn" @click.stop="navigatePhoto(1)">›</button>
        </div>

        <div class="photo-grid box">
            <div v-for="photo in filteredPhotos" :key="photo.id" class="photo-item" @click="openModal(photo)">
                <div class="image-wrapper">
                    <!-- Render Image if type is image -->
                    <img v-if="photo.type === 'image'" :src="photo.url" :alt="photo.title" />

                    <!-- Render Video Thumbnail if type is video -->
                    <div v-else-if="photo.type === 'video'">
                        <video :src="photo.url" muted preload="metadata" />
                        <div class="play-overlay">
                            <span class="play-icon">▶</span>
                        </div>
                    </div>
                    <!--<video v-else-if="photo.type === 'video'" :src="photo.url" muted preload="metadata" />-->
                </div>

                <div class="photo-info">
                    <h3>{{ photo.title }}</h3>
                    <div class="tags-container">
                        <span v-for="tag in photo.categories" :key="tag" class="tag-badge">
                            {{ tag }}
                        </span>
                    </div>
                </div>
            </div>

        </div>
    </div>

</template>

<style lang="scss">
#gallery-title {
    margin-top: 5%;
}

#gallery {
    columns: 4;

    .box {
        //background: var(--gallery-bg);

        /*width: 300px;*/
        width: 100%;
        margin: 2%;

        border-radius: 25px;
        //transition: var(--transition);

        /*&:hover {
            transform: var(--transform);
        }*/

        img,
        iframe,
        video {
            width: 95%;

            margin: 2% 2.5%;

            border-radius: 25px;

            //transition: var(--transition);
            //cursor: pointer;

            /*&:hover {
                transform: var(--transform);
            }*/
        }

        .comment {
            color: var(--pastel-color-2);

            font-size: 30px;
            font-weight: 450;

            text-align: center;
            text-decoration: none !important;
        }
    }
}

#categories-div-arrow {
    width: 70%;
    margin-bottom: 2%;

    font-size: 30px;

    display: flex;
    justify-content: center;
    //justify-content: space-between;
    justify-self: center !important;
    place-items: center;

    button {
        color: var(--text-color);
        background: none;

        margin-left: 30px;
    }
}

.gallery-container {
    max-width: 1200px;

    margin: 0 auto;
    padding: 20px;

    /* Search Bar */
    .search-container {
        margin-bottom: 20px;

        justify-content: center;
        text-align: center;
        justify-self: center;

        .search-bar {
            width: 50vw;
            //max-width: 400px;

            padding: 12px;

            border: 2px solid var(--pastel-color-2);
            border-radius: 25px;

            font-size: 16px;
        }
    }

    /* Tabs */
    .tabs {
        margin-bottom: 30px;
        gap: 10px;

        display: flex;
        justify-content: center;
        flex-wrap: wrap;

        transition: 5s;

        button {
            background: var(--text-color);

            padding: 10px 20px;
            border: 1px solid var(--pastel-color-2);

            border-radius: 20px;
            font-weight: bold;

            transition: var(--transition);
            cursor: pointer;

            &:hover {
                color: var(--text-color);
                background: var(--main-color);
            }

            &.active {
                color: var(--text-color);
                background: var(--main-color);

                border-color: var(--main-color);
            }
        }
    }

    /* Card Grid Layout */
    .photo-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
        gap: 20px;

        .photo-item {
            background: var(--dark-color);

            border-radius: 12px;
            border: 1px solid var(--pastel-color-2);

            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);

            transition: transform var(--transition), box-shadow 0.2s;

            cursor: pointer;
            overflow: hidden;

            &:hover {
                box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
                transform: translateY(-5px);

                /*.play-overlay {
                    background: rgba(0, 0, 0, 0.4);
                }*/

                .play-icon {
                    color: var(--text-color);
                    background: var(--main-color);
                    //background: #42b883;

                    transform: scale(1.1);
                    transition: var(--transition);
                }
            }

            .image-wrapper {
                background: #222;

                width: 100%;
                height: 220px;

                position: relative;
                overflow: hidden;

                img,
                video {
                    width: 100%;
                    height: 100%;
                    object-fit: cover;
                    display: block;
                }

                /*img {
                    width: 100%;
                    height: 35vh;
                    object-fit: cover;
                    display: block;
                }

                video {
                    width: 100%;
                    height: 220px;

                    object-fit: cover;

                    display: block;
                }*/
            }

            .photo-info {
                padding: 15px;

                h3 {
                    color: var(--white-color);

                    margin: 0 0 10px 0;
                    font-size: 18px;
                }
            }
        }
    }

    /* Small Category Badge Tags */
    .tags-container,
    .modal-tags {
        gap: 6px;

        display: flex;
        flex-wrap: wrap;
    }

    .tag-badge {
        color: var(--text-color);
        background: var(--main-color);

        padding: 4px 10px;
        border-radius: 12px;

        font-size: 12px;
        font-weight: 500;

        text-transform: uppercase;
    }

    /* Modal */
    .modal-overlay {
        background: rgba(0, 0, 0, 0.9);

        top: 0;
        left: 0;
        right: 0;
        bottom: 0;

        display: flex;
        align-items: center;
        justify-content: center;

        position: fixed;

        z-index: 1000;

        /* Navigation buttons */
        .nav-btn {
            color: var(--text-color);
            background: rgba(255, 255, 255, 0.15);

            top: 50%;

            width: 60px;
            height: 60px;
            border-radius: 50%;

            font-size: 48px;

            border: none;
            position: absolute;

            display: flex;
            align-items: center;
            justify-content: center;

            transition: var(--transition);
            transform: translateY(-50%);

            cursor: pointer;
            user-select: none;

            &:hover {
                background: rgba(255, 255, 255, 0.3);
            }
        }

        .prev-btn {
            left: 40px;
        }

        .next-btn {
            right: 40px;
        }

        .modal-content {
            background: var(--dark-color);

            max-width: 80%;
            max-height: 85%;

            padding: 25px;
            border-radius: 12px;

            text-align: center;

            position: relative;

            img {
                max-width: 100%;
                max-height: 65vh;

                object-fit: contain;

                border-radius: 15px;
            }

            h2 {
                color: var(--text-color);

                margin: 15px 0 10px 0;
                font-size: 22px;
            }


            .close-btn {
                color: var(--text-color);
                background: transparent;

                top: 2.5px;
                right: 3.5px;

                font-size: 50px;

                position: absolute;

                border: none;
                cursor: pointer;
            }

            .modal-video-player {
                background: #000;

                max-width: 100%;
                max-height: 65vh;

                border-radius: 6px;
                outline: none;

            }

        }
    }

}

.play-overlay {
    //background: rgba(0, 0, 0, 0.25);

    top: 0;
    left: 0;
    right: 0;
    bottom: 0;

    display: flex;
    align-items: center;
    justify-content: center;
    justify-self: center;

    position: absolute;
    transition: background 0.2s;

    .play-icon {
        color: #222;
        background: var(--text-color);

        width: 50px;
        height: 50px;

        //padding-left: 4px;
        border-radius: 50%;

        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);

        font-size: 2rem;
        //font-size: 50px;

        display: flex;
        align-items: center;
        justify-content: center;

        transition: var(--transition);
        //transition: transform 0.2s;
    }
}

@media (max-width: 600px) {
    .photo-grid {
        grid-template-columns: 1fr 1fr !important;
    }

    .nav-btn {
        width: 45px;
        height: 45px;
        font-size: 32px;
    }

    .prev-btn {
        left: 10px;
    }

    .next-btn {
        right: 10px;
    }

    .gallery-container {
        .search-container {
            .search-bar {
                width: 90vw !important;
            }
        }
    }
}

@media (max-width: 400px) {
    .photo-grid {
        grid-template-columns: 1fr !important;
    }
}
</style>