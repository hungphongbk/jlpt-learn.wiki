# はじめまして！

This is my small project was built for supplies my needs on learning Japanese, which is kinda extremely difficult to remember a huge of vocabulary, Kanji characters and grammars. The way this app works was suitable for me (based on my own experience on learning Chinese before), and I have no idea would it works for another one but it worths to try.

## Story behind

At first, I started learning Japanese one year ago (let me keep the reason privately), just passed JLPT N5 cerfificate on December 2022 and still learning now for the goal of archiving JLPT N4 certificate on this July.

I have so various of learning sources: Official books (Minna No Nihongo, Soumatome), online dictionaries (Jisho, Mazii), and also my teacher and only one Japanese friend who can helps me improve significantly my kaiwa (reality conversation).

After several months I see one big problem is memorizes its vocabulary. And since the first time I use Duolingo as another conveniently studying material, I really like the game I called "match words", it really helps me a lot on remember better.

But there is no tools which have the same function as Duolingo were build based on Minna No Nihongo & JLPT program (*they are 2 different learning paths*) as I spend a quite long time to research. So that's how this project inspired.

## Description

This project include 2 things:

### 1/ Web Application

Repo [https://github.com/hungphongbk/jlpt-learn](https://github.com/hungphongbk/jlpt-learn)

> I use this platform only for entered new words I've learned after a studying day.

#### Technical specifications

- **Next.js v13** (for the experimentation of their `/app` routes), hosted by **Vercel**
- **Typescript**, of course I prefer TS more than pure JS
- **GraphQL Yoga** as a serverside, implemented on **Next.js** API directory
- **Apollo GraphQL React client** as a clientside
- **GraphQL codegen** allows me to generate automatically typings for serverside resolvers implementation, and clientside usage.

- **Firebase / Firestore** as database *since this project in a quick, simple & speedy way ("instant noodles way" - Vietnamese often said). But I think one day data as big as reaches out to Firebase free-plan barrier I will migrate & setup everything on my own.*
- **Redis** for caching GraphQL resolvers temporarily, helps me a lot on reduce firestore metrics insight and also reduce GQL API calls speed.
- UI is very simple, based on **Chakra UI** [https://chakra-ui.com/](https://chakra-ui.com/) and **TailwindCss** [https://tailwindcss.com/](https://tailwindcss.com/)

<img width="640" alt="image" src="https://github.com/hungphongbk/jlpt-learn/assets/9527131/b6c1e8dd-40d4-4d66-902c-39a159fe7089">

Tags were organized hierachily (like inside `Minna No Nihongo` has children `第一課,第二課,...` etc

#### Screenshots

<img width="640" alt="image" src="https://github.com/hungphongbk/jlpt-learn/assets/9527131/63256a9b-b057-468e-89df-716e92461a7e">

Vocabulary management. It was organized by tags on the left side.

<table>
<tr>
<td><img width="872" alt="image" src="https://github.com/hungphongbk/jlpt-learn/assets/9527131/46146505-9ca0-4ebb-91c7-aa4cbcc995ac"></td>
<td><img width="860" alt="image" src="https://github.com/hungphongbk/jlpt-learn/assets/9527131/0f7b2efd-5a5f-4f8f-961b-a50600dc0ed3"></td>
</tr>
</table>

Add new word dialog. For the convenience, I using both Jisho & [JDict](https://jdict.net/) for the suggestion of kana, kanji & meaning instead of enter everything manually. Big kanji boxes is just the particular way Vietnamese remember characters using something called `Hán Việt`

### 2/ Mobile app

> I'm totally new in Flutter. The reason why I choose Flutter to implement just for build-up experiences as I would like to learning new programming language, new platform. The same with Swift/iOS.

Repo Repo [https://github.com/hungphongbk/jlpt-learn-mobile](https://github.com/hungphongbk/jlpt-learn-mobile)

#### Screenshots

![3419926B-D5AF-45D4-BE65-5137BE9A849C_1_105_c](https://github.com/hungphongbk/jlpt-learn/assets/9527131/81c439a9-5a8c-46d3-899e-70f8f2d5864e)

#### Technical specifications

- **Dart/Flutter**
- **iOS Swift UI** for some native dialogs, and a sharing extension that allows me to input new word from screenshots powerred by iOS text recognization. I need it since you know like, how to entered one new Chinese/Japanese word manually when you don't know their pronunciation?
- **Apollo GraphQL client for iOS** connecting to Web Application, download words and initialize the game as screenshot above.