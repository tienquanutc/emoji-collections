# emoji-collections

110 hand-picked emoji sets for holidays, seasons, moods, aesthetics and countries, as plain JSON. 7,731 emoji in total, grouped into named sections.

Curated by [EmojiSet](https://emojiset.com/collections), where you can browse every set and copy any emoji in one tap.

## Files

- `collections.json`: every collection in one array.
- `collections/<slug>.json`: one file per collection.

Each collection looks like this:

```json
{
  "slug": "halloween-emoji",
  "name": "Halloween",
  "group": "holidays",
  "cover": "🎃",
  "description": "Halloween falls on October 31 and is all about pumpkins, ghosts…",
  "emojis": [
    "👻",
    "💀",
    "☠️",
    "🧙‍♀️",
    "🧙",
    "…"
  ],
  "sections": [
    {
      "title": "Spooky Characters",
      "emojis": [
        "👻",
        "💀",
        "☠️",
        "…"
      ]
    }
  ],
  "combos": [
    {
      "text": "🎃👻🦇",
      "title": "Happy Halloween"
    }
  ],
  "url": "https://emojiset.com/collection/halloween-emoji"
}
```

- `emojis`: every emoji in the set, without duplicates, in display order.
- `sections`: the same emoji split into themed groups.
- `combos`: ready-made emoji strings for captions and messages (not every set has them).

## Use it

```js
const res = await fetch('https://raw.githubusercontent.com/tienquanutc/emoji-collections/main/collections/christmas-emoji.json');
const { name, emojis } = await res.json();
console.log(name, emojis.join(' '));
```

## All collections

### Holidays

| | Collection | Emoji |
|---|---|---|
| 🎃 | [Halloween](https://emojiset.com/collection/halloween-emoji) | 80 |
| 🎄 | [Christmas](https://emojiset.com/collection/christmas-emoji) | 73 |
| 🎆 | [New Year](https://emojiset.com/collection/new-year-emoji) | 82 |
| 💘 | [Valentine's Day](https://emojiset.com/collection/valentines-day-emoji) | 70 |
| 💐 | [Women's Day](https://emojiset.com/collection/womens-day-emoji) | 77 |
| 🌷 | [Mother's Day](https://emojiset.com/collection/mothers-day-emoji) | 73 |
| 👔 | [Father's Day](https://emojiset.com/collection/fathers-day-emoji) | 76 |
| 🥚 | [Easter](https://emojiset.com/collection/easter-emoji) | 68 |
| 🏳️‍🌈 | [Pride Month](https://emojiset.com/collection/pride-emoji) | 71 |
| 🎓 | [Graduation](https://emojiset.com/collection/graduation-emoji) | 69 |
| 🎒 | [Back to School](https://emojiset.com/collection/back-to-school-emoji) | 89 |
| 🌍 | [Earth Day](https://emojiset.com/collection/earth-day-emoji) | 102 |
| 📅 | [World Emoji Day](https://emojiset.com/collection/world-emoji-day) | 97 |
| 🎆 | [Independence Day](https://emojiset.com/collection/independence-day-emoji) | 118 |
| 🛠️ | [Labour Day](https://emojiset.com/collection/labour-day-emoji) | 103 |
| 🤝 | [Friendship Day](https://emojiset.com/collection/friendship-day-emoji) | 83 |
| 👨 | [Men's Day](https://emojiset.com/collection/mens-day-emoji) | 83 |
| 🎀 | [Pink October](https://emojiset.com/collection/pink-october-emoji) | 65 |
| 🌺 | [Remembrance Day](https://emojiset.com/collection/remembrance-day-emoji) | 51 |

### Seasons

| | Collection | Emoji |
|---|---|---|
| 🌱 | [Spring](https://emojiset.com/collection/spring-emoji) | 58 |
| 🏖️ | [Summer](https://emojiset.com/collection/summer-emoji) | 63 |
| 🍂 | [Autumn](https://emojiset.com/collection/autumn-emoji) | 56 |
| ❄️ | [Winter](https://emojiset.com/collection/winter-emoji) | 47 |

### Feelings

| | Collection | Emoji |
|---|---|---|
| ❤️ | [Love](https://emojiset.com/collection/love-emoji) | 78 |
| 😂 | [Laughing](https://emojiset.com/collection/laughing-emoji) | 57 |
| 😭 | [Crying](https://emojiset.com/collection/crying-emoji) | 51 |
| 😢 | [Sad](https://emojiset.com/collection/sad-emoji) | 78 |
| 😡 | [Angry](https://emojiset.com/collection/angry-emoji) | 64 |
| 😘 | [Kiss](https://emojiset.com/collection/kiss-emoji) | 56 |
| 😏 | [Flirty](https://emojiset.com/collection/flirty-emoji) | 61 |
| 🥳 | [Party](https://emojiset.com/collection/party-emoji) | 84 |
| 🤗 | [Hugs](https://emojiset.com/collection/hugs-emoji) | 72 |
| 💀 | [Skull](https://emojiset.com/collection/skull-emoji) | 61 |
| 🔥 | [Hype](https://emojiset.com/collection/hype-emoji) | 64 |
| 😴 | [Sleepy](https://emojiset.com/collection/sleepy-emoji) | 64 |

### Aesthetic

| | Collection | Emoji |
|---|---|---|
| ✨ | [Aesthetic](https://emojiset.com/collection/aesthetic-emoji) | 97 |
| 🖤 | [Dark Aesthetic](https://emojiset.com/collection/dark-aesthetic-emoji) | 66 |
| 🩷 | [Pink](https://emojiset.com/collection/pink-emoji) | 79 |
| 💙 | [Blue](https://emojiset.com/collection/blue-emoji) | 67 |
| 💜 | [Purple](https://emojiset.com/collection/purple-emoji) | 65 |
| 🤍 | [White](https://emojiset.com/collection/white-emoji) | 71 |
| 💚 | [Green](https://emojiset.com/collection/green-emoji) | 60 |
| 🌈 | [Rainbow](https://emojiset.com/collection/rainbow-emoji) | 63 |
| 🍄 | [Cottagecore](https://emojiset.com/collection/cottagecore-emoji) | 101 |
| 💿 | [Y2K](https://emojiset.com/collection/y2k-emoji) | 91 |
| 🧚 | [Fairy](https://emojiset.com/collection/fairy-emoji) | 86 |

### Life

| | Collection | Emoji |
|---|---|---|
| 👶 | [Baby](https://emojiset.com/collection/baby-emoji) | 78 |
| 🎂 | [Birthday](https://emojiset.com/collection/birthday-emoji) | 85 |
| 🍀 | [Good Luck](https://emojiset.com/collection/good-luck-emoji) | 70 |
| 🎊 | [Congratulations](https://emojiset.com/collection/congratulations-emoji) | 66 |
| 💍 | [Wedding](https://emojiset.com/collection/wedding-emoji) | 79 |
| 🥂 | [Anniversary](https://emojiset.com/collection/anniversary-emoji) | 79 |
| 🤒 | [Get Well Soon](https://emojiset.com/collection/get-well-soon-emoji) | 77 |
| 🕊️ | [Condolences](https://emojiset.com/collection/condolences-emoji) | 56 |
| ☀️ | [Good Morning](https://emojiset.com/collection/good-morning-emoji) | 71 |
| 🙏 | [Thank You](https://emojiset.com/collection/thank-you-emoji) | 73 |
| 🌙 | [Good Night](https://emojiset.com/collection/good-night-emoji) | 69 |

### Lifestyle

| | Collection | Emoji |
|---|---|---|
| 🏋️ | [Gym](https://emojiset.com/collection/gym-emoji) | 81 |
| ⚽ | [Football](https://emojiset.com/collection/football-emoji) | 90 |
| 🎮 | [Gaming](https://emojiset.com/collection/gaming-emoji) | 95 |
| 🎵 | [Music](https://emojiset.com/collection/music-emoji) | 69 |
| 📚 | [Study](https://emojiset.com/collection/study-emoji) | 99 |
| 💼 | [Work](https://emojiset.com/collection/work-emoji) | 102 |
| 💰 | [Money](https://emojiset.com/collection/money-emoji) | 64 |
| ✈️ | [Travel](https://emojiset.com/collection/travel-emoji) | 107 |
| ☕ | [Coffee](https://emojiset.com/collection/coffee-emoji) | 69 |
| 🐶 | [Pets](https://emojiset.com/collection/pets-emoji) | 64 |
| 🌸 | [Flowers](https://emojiset.com/collection/flowers-emoji) | 47 |
| 🌿 | [Plants](https://emojiset.com/collection/plants-emoji) | 55 |
| 🌦️ | [Weather](https://emojiset.com/collection/weather-emoji) | 60 |
| 🌌 | [Space](https://emojiset.com/collection/space-emoji) | 46 |
| ♈ | [Zodiac](https://emojiset.com/collection/zodiac-emoji) | 58 |

### Sports

| | Collection | Emoji |
|---|---|---|
| 🏅 | [Olympics](https://emojiset.com/collection/olympics-emoji) | 80 |
| ⛷️ | [Winter Olympics](https://emojiset.com/collection/winter-olympics-emoji) | 53 |
| 🏆 | [World Cup](https://emojiset.com/collection/world-cup-emoji) | 72 |
| ⚽ | [Euro](https://emojiset.com/collection/euro-emoji) | 73 |

### Countries & regions

| | Collection | Emoji |
|---|---|---|
| 🧧 | [Lunar New Year](https://emojiset.com/collection/lunar-new-year-emoji) | 98 |
| 🌙 | [Ramadan](https://emojiset.com/collection/ramadan-emoji) | 76 |
| 🪔 | [Diwali](https://emojiset.com/collection/diwali-emoji) | 76 |
| 🥮 | [Mid-Autumn Festival](https://emojiset.com/collection/mid-autumn-emoji) | 62 |
| 🐑 | [Eid al-Adha](https://emojiset.com/collection/eid-al-adha-emoji) | 77 |
| 🕌 | [Jummah Mubarak](https://emojiset.com/collection/jummah-emoji) | 59 |
| 🌸 | [Vietnamese Women's Day](https://emojiset.com/collection/vietnamese-womens-day-emoji) | 73 |
| 👩‍🏫 | [Teachers' Day](https://emojiset.com/collection/teachers-day-emoji) | 70 |
| 🧒 | [Children's Day](https://emojiset.com/collection/childrens-day-emoji) | 76 |
| 🎨 | [Holi](https://emojiset.com/collection/holi-emoji) | 65 |
| 🕉️ | [Navratri](https://emojiset.com/collection/navratri-emoji) | 59 |
| 🐘 | [Ganesh Chaturthi](https://emojiset.com/collection/ganesh-chaturthi-emoji) | 51 |
| 🌾 | [Pongal](https://emojiset.com/collection/pongal-emoji) | 52 |
| 💦 | [Songkran](https://emojiset.com/collection/songkran-emoji) | 60 |
| 🪷 | [Loy Krathong](https://emojiset.com/collection/loy-krathong-emoji) | 55 |
| 🪷 | [Vesak](https://emojiset.com/collection/vesak-emoji) | 55 |
| 🌸 | [Hanami](https://emojiset.com/collection/hanami-emoji) | 56 |
| 🎋 | [Tanabata](https://emojiset.com/collection/tanabata-emoji) | 49 |
| 🍫 | [White Day](https://emojiset.com/collection/white-day-emoji) | 56 |
| 🛍️ | [Singles' Day](https://emojiset.com/collection/singles-day-emoji) | 67 |
| 💞 | [Qixi Festival](https://emojiset.com/collection/qixi-emoji) | 49 |
| 🐉 | [Dragon Boat Festival](https://emojiset.com/collection/dragon-boat-festival-emoji) | 59 |
| 🏮 | [Lantern Festival](https://emojiset.com/collection/lantern-festival-emoji) | 53 |
| 🎭 | [Carnival](https://emojiset.com/collection/carnival-emoji) | 62 |
| 💀 | [Day of the Dead](https://emojiset.com/collection/day-of-the-dead-emoji) | 57 |
| 🌮 | [Cinco de Mayo](https://emojiset.com/collection/cinco-de-mayo-emoji) | 55 |
| 🍺 | [Oktoberfest](https://emojiset.com/collection/oktoberfest-emoji) | 58 |
| 👑 | [King's Day](https://emojiset.com/collection/kings-day-emoji) | 52 |
| ☀️ | [Midsummer](https://emojiset.com/collection/midsummer-emoji) | 73 |
| 🦃 | [Thanksgiving](https://emojiset.com/collection/thanksgiving-emoji) | 53 |
| 🛒 | [Black Friday](https://emojiset.com/collection/black-friday-emoji) | 84 |
| 🏈 | [Super Bowl](https://emojiset.com/collection/super-bowl-emoji) | 76 |
| 🍀 | [St. Patrick's Day](https://emojiset.com/collection/st-patricks-day-emoji) | 66 |
| 🕎 | [Hanukkah](https://emojiset.com/collection/hanukkah-emoji) | 65 |

## License

[CC BY 4.0](LICENSE). Use the data anywhere, including commercial projects, as long as you credit EmojiSet with a link, for example: `Emoji collections by EmojiSet (https://emojiset.com/collections)`.

Emoji characters are part of the Unicode Standard; this repository covers the selection, grouping and descriptions.
