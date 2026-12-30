# Card elements

What `@vaic/lisa-sdk/ui` exports. Import it in a card file only.

## Avatar

The round picture of a person, or their initials.

Example:

```ts
<Avatar name="Maria Huber" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `name` | no | The name the initials come from. |
| `src` | no | The address of a photo. |

## Badge

A small label with a look you choose.

Example:

```ts
<Badge variant="secondary">Draft</Badge>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `variant` | no | The look: `"default"`, `"secondary"`, `"outline"`, `"destructive"`, `"success"` or `"warning"`. |
| `children` | no | What is shown inside. |

## Button

A button inside the card. LISA's own Confirm and Decline sit outside the
card.

Example:

```ts
<Button variant="secondary" onClick={() => setInput({ slot: "morning" })}>Morning</Button>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `onClick` | no | Called when the person presses the button. |
| `disabled` | no | Greys the button out. |
| `variant` | no | The look: `"primary"` (default), `"secondary"`, `"outline"` or `"destructive"`. |
| `children` | no | What is shown inside. |

## Checkbox

A box to tick.

Example:

```ts
<Checkbox checked={input.express} onCheckedChange={(checked) => setInput({ express: checked === true })} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `checked` | no | Whether the box is ticked. |
| `onCheckedChange` | no | Called with the new state. |
| `disabled` | no | Greys the box out. |
| `id` | no | The id a `Label` names in `htmlFor`. |

## Choice

One value of two to five, all of them visible.

Example:

```ts
<Choice label="Size" value={input.size} options={sizes} onValueChange={(size) => setInput({ size })} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `options` | no | The two to five values, each with its `value` and its `label`. |
| `value` | no | The chosen value. |
| `onValueChange` | yes | Called with the new value. |
| `label` | no | The name a screen reader says. |
| `disabled` | no | Greys the control out. |

## CustomerCard

A person with lines of text under the name.

Example:

```ts
<CustomerCard name="Maria Huber" lines={["+43 1 234 56 78"]} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `name` | no | The name. |
| `src` | no | The address of a photo. |
| `lines` | no | The lines under the name. |

## Emphasis

Bold text.

Example:

```ts
<Paragraph>Total <Emphasis>{total}</Emphasis></Paragraph>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## Facts

A list of facts: the name on the left, the value on the right.

Example:

```ts
<Facts items={[{ label: "Part", value: "A-100" }]} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `items` | no | The facts. `value` may be a text, a number or an element; a missing one is a dash. |

## Field

A name with its control under it.

Example:

```ts
<Field label="Day" htmlFor="day"><Input id="day" value={input.day} /></Field>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `label` | yes | The name of the control. |
| `htmlFor` | no | The `id` of the control. |
| `children` | yes | The control. |

## FileTile

A file with its icon, name and ending. It opens nothing: the address is shown
as text.

Example:

```ts
<FileTile name="offer.pdf" mediaType="application/pdf" url={file.url} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `name` | no | The file name. |
| `mediaType` | no | The media type; it decides the colour of the icon. |
| `url` | no | The `https` address, shown under the name. |

## FileTypeIcon

The icon of a file type.

Example:

```ts
<FileTypeIcon name="offer.pdf" size="sm" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `name` | no | The file name; its ending is written on the icon. |
| `mediaType` | no | The media type; it decides the colour. |
| `size` | no | `"sm"` or `"md"` (default). |

## Heading

The heading of a section.

Example:

```ts
<Heading>Offer</Heading>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## Input

A text field of one line.

Example:

```ts
<Input id="day" type="date" value={input.day} disabled={disabled} onChange={(event) => setInput({ day: event.target.value })} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `value` | no | The text shown. |
| `onChange` | no | Called on every change; the text is `event.target.value`. |
| `disabled` | no | Greys the field out. |
| `id` | no | The id a `Field` or `Label` names in `htmlFor`. |

## KeyNumbers

Large numbers, each over its name.

Example:

```ts
<KeyNumbers items={[{ label: "Available", value: 4, accent: true }]} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `items` | no | The numbers. `accent: true` tints a tile. |

## Label

The name of a field.

Example:

```ts
<Label htmlFor="day">Day</Label>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `htmlFor` | no | The `id` of the field. |
| `children` | no | What is shown inside. |

## LicencePlate

A licence plate.

Example:

```ts
<LicencePlate plate="W 123 AB" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `plate` | no | The number as it is written. |

## Link

An address as text the person can copy. The frame cannot open it.

Example:

```ts
<Link href="https://acme.example/a-100" label="Data sheet" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `href` | no | The `https` address. |
| `label` | no | The text above the address. |

## List

A list with dots or numbers.

Example:

```ts
<List ordered items={["Confirm", "Bring the car"]} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `items` | no | The entries: texts or elements. |
| `ordered` | no | `true` for numbers instead of dots. |

## Paragraph

A paragraph. Line breaks of the text are kept.

Example:

```ts
<Paragraph>{result.output.note}</Paragraph>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## Picture

A picture. A click opens it large in LISA. A confirmation card shows only
`data:` pictures, a result card also those on your verified domains.

Example:

```ts
<Picture src={result.output.photo} alt="Front view" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `src` | no | The address of the picture. |
| `alt` | no | What the picture shows, in words. |

## ProductIcon

The icon of a LISA product.

Example:

```ts
<ProductIcon product="appointment-planner" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `product` | no | The product, for example `"crm-system"`. |
| `size` | no | `"sm"` (default) or `"md"`. |

## RadioGroup

One value of several, each on its own row. Holds `RadioGroupItem`s.

Example:

```ts
<RadioGroup value={input.slot} onValueChange={(slot) => setInput({ slot })}><Row><RadioGroupItem id="am" value="am" /><Label htmlFor="am">Morning</Label></Row></RadioGroup>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `value` | no | The chosen value. |
| `onValueChange` | no | Called with the new value. |
| `disabled` | no | Greys the whole group out. |
| `children` | no | The options. |

## RadioGroupItem

One option of a `RadioGroup`. In a `Row` with its `Label` it is shown as an
option row.

Example:

```ts
<RadioGroupItem id="am" value="am" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `value` | yes | The value chosen by this option. |
| `id` | no | The id its `Label` names in `htmlFor`. |
| `disabled` | no | Greys the option out. |

## Row

Children side by side; they wrap when the card is narrow.

Example:

```ts
<Row><Avatar name="Maria Huber" /><Paragraph>Maria Huber</Paragraph></Row>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |
| `align` | no | How the items stand in the row: `"center"` (default) or `"start"`, by their top edge. |

## Select

One value from a long list.

Example:

```ts
<Select value={input.branch} options={[{ value: "vie", label: "Vienna" }]} onValueChange={(branch) => setInput({ branch })} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `options` | yes | The values to choose from, each with its `value` and its `label`. |
| `value` | no | The chosen value. |
| `onValueChange` | yes | Called with the new value. |
| `disabled` | no | Greys the list out. |
| `id` | no | The id a `Field` or `Label` names in `htmlFor`. |

## Stack

Children one under another, with even gaps.

Example:

```ts
<Stack><Heading>Offer</Heading><Facts items={facts} /></Stack>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## Status

A small label coloured by its meaning.

Example:

```ts
<Status tone="good" label="In stock" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `label` | no | The text. |
| `tone` | no | The meaning: `"neutral"` (default), `"good"`, `"warning"` or `"bad"`. |

## Switch

An on and off switch.

Example:

```ts
<Switch checked={input.reminder} onCheckedChange={(reminder) => setInput({ reminder })} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `checked` | no | Whether the switch is on. |
| `onCheckedChange` | no | Called with the new state. |
| `disabled` | no | Greys the switch out. |
| `id` | no | The id a `Label` names in `htmlFor`. |

## Table

A table. It scrolls sideways when it is too wide.

Example:

```ts
<Table><TableBody><TableRow><TableCell>A-100</TableCell></TableRow></TableBody></Table>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## TableBody

The rows of a `Table`.

Example:

```ts
<TableBody>{rows}</TableBody>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## TableCaption

A line of text under a `Table`.

Example:

```ts
<TableCaption>Prices without VAT</TableCaption>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## TableCell

A cell of a row.

Example:

```ts
<TableCell>A-100</TableCell>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## TableFooter

The closing rows of a `Table`, for a sum.

Example:

```ts
<TableFooter><TableRow><TableCell>Total</TableCell></TableRow></TableFooter>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## TableHead

A cell of a heading row.

Example:

```ts
<TableHead>Part</TableHead>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## TableHeader

The heading rows of a `Table`.

Example:

```ts
<TableHeader><TableRow><TableHead>Part</TableHead></TableRow></TableHeader>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## TableRow

One row of a `Table`.

Example:

```ts
<TableRow><TableCell>A-100</TableCell></TableRow>
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `children` | no | What is shown inside. |

## Textarea

A text field of several lines.

Example:

```ts
<Textarea value={input.note} onChange={(event) => setInput({ note: event.target.value })} />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `value` | no | The text shown. |
| `onChange` | no | Called on every change; the text is `event.target.value`. |
| `disabled` | no | Greys the field out. |
| `id` | no | The id a `Field` or `Label` names in `htmlFor`. |

## VehiclePhoto

The photo of a vehicle, or a car icon when there is none.

Example:

```ts
<VehiclePhoto src={car.photo} alt="VW Golf" size="lg" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `src` | no | The address of the photo. |
| `alt` | no | What the photo shows, in words. |
| `size` | no | `"sm"`, `"md"` (default) or `"lg"`. |

## VideoPlayer

A small tile with a frame of the video and a Play button; a click opens the
video large in LISA. Only in a result card and only from your verified
domains. It never starts by itself.

Example:

```ts
<VideoPlayer src={result.output.video} label="Walk around" />
```

| Prop | Required | Meaning |
| --- | --- | --- |
| `src` | no | The address of the video. |
| `label` | no | What the video shows, in words. |

## defineCard

```ts
export const defineCard: TDefineCard
```

Tells LISA which components the file provides. Call it exactly once, at the
end of the file. LISA shows its generic view when it is not called, called
twice, or when the view LISA asks for is missing.

Example:

```ts
defineCard({ confirmation: Confirm, result: Result });
```

## formatDate

```ts
export const formatDate: TCardFormatters["formatDate"] =
  onlyInCard("formatDate");

/**
 * A date and a time in the time zone of the person's browser. A text that is not
 * a date comes back as it is.
 *
 * @example
 * formatDateTime("2026-03-05T14:30:00Z", { language });
 */
export const formatDateTime: TCardFormatters["formatDateTime"] =
  onlyInCard("formatDateTime");

/**
 * An amount with its ISO 4217 currency. An amount or a currency that cannot be
 * used gives the amount back as text.
 *
 * @example
 * formatMoney(89.9, { currency: "EUR", language });
 */
export const formatMoney: TCardFormatters["formatMoney"] =
  onlyInCard("formatMoney");
```

A date the way LISA writes it. No time zone shifts the day. A text that is not
a date comes back as it is.

Example:

```ts
formatDate("2026-03-05", { language });
```

## formatDateTime

```ts
export const formatDateTime: TCardFormatters["formatDateTime"] =
  onlyInCard("formatDateTime");

/**
 * An amount with its ISO 4217 currency. An amount or a currency that cannot be
 * used gives the amount back as text.
 *
 * @example
 * formatMoney(89.9, { currency: "EUR", language });
 */
export const formatMoney: TCardFormatters["formatMoney"] =
  onlyInCard("formatMoney");
```

A date and a time in the time zone of the person's browser. A text that is not
a date comes back as it is.

Example:

```ts
formatDateTime("2026-03-05T14:30:00Z", { language });
```

## formatMoney

```ts
export const formatMoney: TCardFormatters["formatMoney"] =
  onlyInCard("formatMoney");
```

An amount with its ISO 4217 currency. An amount or a currency that cannot be
used gives the amount back as text.

Example:

```ts
formatMoney(89.9, { currency: "EUR", language });
```

## Fragment

```ts
export const Fragment: TCardElement<{ children?: TCardNode }> =
  onlyInCard("Fragment");

/** The types the editor checks JSX of a card with. */
export namespace JSX {
  export type ElementType = ReactJsx.ElementType;
  export interface Element extends ReactJsx.Element {}
  export interface ElementClass extends ReactJsx.ElementClass {}
  export interface ElementAttributesProperty
    extends ReactJsx.ElementAttributesProperty {}
  export interface ElementChildrenAttribute
    extends ReactJsx.ElementChildrenAttribute {}
  export type LibraryManagedAttributes<TComponent, TProps> =
    ReactJsx.LibraryManagedAttributes<TComponent, TProps>;
  export interface IntrinsicAttributes extends ReactJsx.IntrinsicAttributes {}
  export interface IntrinsicClassAttributes<TInstance>
    extends ReactJsx.IntrinsicClassAttributes<TInstance> {}
  export interface IntrinsicElements extends ReactJsx.IntrinsicElements {}
}
```

What `<>…</>` becomes: children without an element around them.

## ICardChatFile

```ts
export interface ICardChatFile extends IRuntimeChatFile {
  /** The id the input holds. Send this back, never the name. */
  fileId: string;
  /** The file name, for the person. */
  name: string;
  /** The media type, for example `image/jpeg`. */
  mediaType: string;
  /** The size in bytes. */
  sizeBytes: number;
}
```

A file of the chat that a `chat-file` field of the input names.

## ICardResult

```ts
export interface ICardResult<TOutput, TDisplay> {
  /** The `output` of the answer, only with the fields of `outputSchema`. */
  output: TOutput;
  /**
   * The `display` of the answer. An Action with a `displaySchema` always has it:
   * LISA refuses an answer without. Only a result stored before the Action had
   * one lacks it; a card that reads it then throws, and LISA shows its own view.
   * Without a `displaySchema` it is `undefined`.
   */
  display: TDisplay;
}
```

What your server answered.

## ICardResultFile

```ts
export interface ICardResultFile extends IRuntimeResultFile {
  /** The file name. */
  name: string;
  /** The media type, for example `video/mp4`. */
  mediaType: string;
  /** The `https` address of the file. */
  url: string;
}
```

A file reference of the result that LISA accepted.

## IConfirmationCardProps

```ts
export interface IConfirmationCardProps<
  TInput extends object = Record<string, unknown>,
> {
  /** The current values: what the AI proposed, with the person's changes. */
  input: TInput;
  /**
   * Merges the given fields into the values and reports them to LISA.
   *
   * @example
   * setInput({ day: "2026-03-05" });
   */
  setInput: (patch: Partial<TInput>) => void;
  /** The language of the person. It can change while the card is open. */
  language: TCardLanguage;
  /** `true` while LISA is sending. Pass it to every field. */
  disabled: boolean;
  /** The files of the chat the input names; an empty list without one. */
  chatFiles: ICardChatFile[];
}
```

What a confirmation card receives.

Example:

```ts
const Confirm = ({ input, setInput, disabled }: IConfirmationCardProps<{ day: string }>) => (
  <Input value={input.day} disabled={disabled} onChange={(event) => setInput({ day: event.target.value })} />
);
```

## IConfirmationView

```ts
export interface IConfirmationView<TInput extends object> {
  /** The component of the confirmation card. */
  confirmation: TCardComponent<IConfirmationCardProps<TInput>>;
}
```

A card shown before a change runs, with values the person can edit.

## IResultCardProps

```ts
export interface IResultCardProps<
  TInput extends object = Record<string, unknown>,
  TOutput = unknown,
  TDisplay = unknown,
> {
  /** What the Action was called with, after the person's changes. */
  input: TInput;
  /** The answer of your server. */
  result: ICardResult<TOutput, TDisplay>;
  /** The accepted attachments of the answer. */
  files: ICardResultFile[];
  /** The language of the person. */
  language: TCardLanguage;
}
```

What a result card receives. It only shows: there is no `setInput`.

Example:

```ts
const Result = ({ result }: IResultCardProps<{ day: string }, { room: string }>) => (
  <Facts items={[{ label: "Room", value: result.output.room }]} />
);
```

## IResultView

```ts
export interface IResultView<TInput extends object, TOutput, TDisplay> {
  /** The component of the result card. */
  result: TCardComponent<IResultCardProps<TInput, TOutput, TDisplay>>;
}
```

A card that shows the result of an Action.

## TCardComponent

```ts
export type TCardComponent<TProps> = (props: TProps) => TCardNode;
```

A component of your card: a function from its props to what is shown.

## TCardLanguage

```ts
export type TCardLanguage = TRuntimeLanguage;
```

The language of the person: `"en"` or `"de"`.

## TCardNode

```ts
export type TCardNode = ReactNode;
```

Anything a card can show: a text, a number, an element, a list of them.

## TCardViews

```ts
export type TCardViews<TInput extends object, TOutput, TDisplay> =
  | (IConfirmationView<TInput> &
      Partial<IResultView<TInput, TOutput, TDisplay>>)
  | (IResultView<TInput, TOutput, TDisplay> &
      Partial<IConfirmationView<TInput>>);
```

What one card file provides: a confirmation card, a result card, or both.

## useEffect

```ts
export const useEffect: TCardHooks["useEffect"]
```

Runs a function after the card is shown, and again when a listed value
changed, as in React.

Example:

```ts
useEffect(() => {
  const timer = setInterval(() => setSeconds((passed) => passed + 1), 1000);
  return () => clearInterval(timer);
}, []);
```

## useRef

```ts
export const useRef: TCardHooks["useRef"]
```

Keeps a value that does not redraw the card when it changes, as in React.

Example:

```ts
const firstInput = useRef(input);
```

## useState

```ts
export const useState: TCardHooks["useState"]
```

Keeps a value between two renderings of the card, as in React.

Example:

```ts
const [isOpen, setIsOpen] = useState(false);
```
