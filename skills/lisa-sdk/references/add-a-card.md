# Add a card

At the end you have your own view inside LISA, shown in `npx @vaic/lisa-cli dev`.

Before: [an Action](write-an-action.md).

A confirmation card is shown before a change runs; the person can edit the values. A result card
shows the answer. Without a card, LISA shows its own view, made from your schemas.

## Write the card

1. Create the card and its samples. You see the line to put into the Action.

   ```sh
   npx @vaic/lisa-cli card book_visit
   ```

2. Put the line into the Action, for example `card: "./cards/book-visit-confirmation.card.tsx"`. You
   see the card in `npx @vaic/lisa-cli dev`.
3. Change the card. A confirmation card gets `input`, `setInput`, `language`, `disabled` and
   `chatFiles`:

```tsx
/** @jsxImportSource @vaic/lisa-sdk/ui */
import {
  Choice,
  defineCard,
  Field,
  type IConfirmationCardProps,
  Input,
  Stack,
} from "@vaic/lisa-sdk/ui";

interface IVisitInput {
  day: string;
  slot: string;
}

const Visit = ({
  input,
  setInput,
  disabled,
  language,
}: IConfirmationCardProps<IVisitInput>) => {
  const isGerman = language === "de";
  return (
    <Stack>
      <Field label={isGerman ? "Tag" : "Day"} htmlFor="day">
        <Input
          id="day"
          type="date"
          value={input.day}
          disabled={disabled}
          onChange={(event) => setInput({ day: event.target.value })}
        />
      </Field>
      <Choice
        label={isGerman ? "Zeit" : "Time"}
        value={input.slot}
        disabled={disabled}
        options={[
          { value: "morning", label: isGerman ? "Vormittag" : "Morning" },
          { value: "afternoon", label: isGerman ? "Nachmittag" : "Afternoon" },
        ]}
        onValueChange={(slot) => setInput({ slot })}
      />
    </Stack>
  );
};

defineCard({ confirmation: Visit });
```

A result card gets `input`, `result`, `files` and `language`. The elements are in
[card elements](card-elements.md).

## Two cards for one Action

A change can have a confirmation card and a result card. Run
`npx @vaic/lisa-cli card book_visit --view result` for the second file and put the printed line into the
Action:

```js
card: {
  confirmation: "./cards/book-visit-confirmation.card.tsx",
  result: "./cards/book-visit-result.card.tsx",
},
```

```tsx
/** @jsxImportSource @vaic/lisa-sdk/ui */
import {
  defineCard,
  Facts,
  type IResultCardProps,
  Stack,
} from "@vaic/lisa-sdk/ui";

interface IVisitInput {
  day: string;
  slot: string;
}

interface IVisitOutput {
  room: string;
}

const VisitResult = ({
  input,
  result,
  language,
}: IResultCardProps<IVisitInput, IVisitOutput>) => (
  <Stack>
    <Facts
      items={[
        { label: language === "de" ? "Tag" : "Day", value: input.day },
        {
          label: language === "de" ? "Raum" : "Room",
          value: result.output.room,
        },
      ]}
    />
  </Stack>
);

defineCard({ result: VisitResult });
```

## Files of the chat

A field with `"format": "chat-file"` holds the id of a file in `input`. `chatFiles` says what the id
is:

```tsx
/** @jsxImportSource @vaic/lisa-sdk/ui */
import {
  defineCard,
  FileTile,
  type IConfirmationCardProps,
  Stack,
} from "@vaic/lisa-sdk/ui";

interface IPhotoInput {
  photo?: string;
}

const SendPhoto = ({
  input,
  chatFiles,
}: IConfirmationCardProps<IPhotoInput>) => {
  const photo = chatFiles.find((file) => file.fileId === input.photo);
  return (
    <Stack>
      <FileTile name={photo?.name} mediaType={photo?.mediaType} />
    </Stack>
  );
};

defineCard({ confirmation: SendPhoto });
```

## Samples

4. Put example data in `<action_code>.samples.json` beside the card. Each sample has a `name`, an
   `input`, and a `result` or a `failure`. See
   `stock_lookup.samples.json` of a project from `npx @vaic/lisa-cli init`.
5. Open the Action in `npx @vaic/lisa-cli dev` and choose a sample. You see the card with it. You can edit the
   values beside the view. No file is written.

A sample whose input names a file of the chat lists it in `chatFiles`:

```json
{
  "samples": [
    {
      "name": "With a photo",
      "input": { "photo": "00000000-0000-4000-8000-000000000001" },
      "chatFiles": [
        {
          "fileId": "00000000-0000-4000-8000-000000000001",
          "name": "damage.jpg",
          "mediaType": "image/jpeg",
          "sizeBytes": 120000
        }
      ],
      "result": { "output": { "received": true } }
    }
  ]
}
```

A sample that does not match a schema is not shown, and the page names the place.

## What a card may not do

The build refuses these and names the file and the line:

- `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon`
- `eval`, `Function(…)`, `import()`
- an npm package, a Node module, an address, `react`
- a file outside the folder of the `lisa.config` file

A card uses LISA's font. It cannot name or load another one. The font covers German and English;
other letters appear in the system font.

Use `useState`, `useEffect` and `useRef` from `@vaic/lisa-sdk/ui`. A built card is at most
100,000 bytes. LISA shows 80 to 480 pixels of height; the rest scrolls. When a card fails, LISA
shows its own view.

| Code of a failed build | Meaning |
|---|---|
| `card_not_built` | a syntax error, or something the frame forbids |
| `source_file_missing` | the file in `card` or `page` is not there |
| `source_outside_project` | the file is outside the folder of the config |
| `card_source_unknown`, `page_source_unknown` | a card ends in `.card.tsx`, `.card.jsx`, `.card.ts` or `.js`; a page in `.html` |
| `view_declared_twice` | one view is named in two of `card`, `page` and `views` |

`npx @vaic/lisa-cli build --out <folder>` writes the files LISA would receive.

## A result page

A result page is one HTML file of yours, served as you wrote it.

1. Name it in the Action: `page: "./pages/offer.html"`. To load from or call other addresses, use
   `page: { file, resourceDomains, connectDomains }`.
2. Open the Action in `npx @vaic/lisa-cli dev`. An address you did not list is blocked, as in LISA.

The messages between the page and LISA, and which Actions a page may call, are in
the contract, section 4.1d.

## Your own screen and widgets

A screen is a page of your server that LISA opens in a large frame
(contract, section 4.1e). Your server
checks its token with `createScreenTokenVerifier`.

1. Start your screen on your machine, for example at `http://localhost:5173/`.
2. Run `npx @vaic/lisa-cli dev --screen http://localhost:5173/`. You see the address that `lisa dev` prints.
3. Give your server the local key id, the verification key, the environment `sandbox` and, as the
   expected issuer, the `LISA_URL` that `lisa dev` prints.
4. Open "Own screen". You see your screen with a made-up person of a made-up dealership.

Your page posts `ready`. Without it within 15 seconds LISA shows "This app's screen is not available
right now".

A widget is the answer of one `read` Action on the dashboard. You declare it in `app.widgets`
(contract, section 4.1f).
`npx @vaic/lisa-cli dev` draws every widget and says what is wrong under it.
