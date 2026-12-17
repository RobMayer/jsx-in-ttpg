# JSX in TabletopPlayground

before:

```typescript
const image = new ImageWidget();
image.setTintColor([1, 1, 1, 0.75]);
image.setUrl("http://somewhere.com/image.png");

const element = new UIElement();
element.widget = image;

refObject.addUI(element);
```

after:

```tsx
const element = new UIElement();
element.widget = render(<image url={"http://somewhere.com/image.png"} color={[1, 1, 1, 0.75]} />);
refObject.addUI(element);
```

# Setting up the JSX transformer.

For now, you'll need to use Typescript, and I'll assume that you're familiar enough with the basics of typescript to know things like what your tsconfig.json file is. If someone wants to make something that'll work with esbuild or what not, I welcome it.

You can also use `yarn create ttpg-package --template tsx` to get a new workspace with jsx-int-tpg set up already.

## changes to tsconfig.json

Add the "jsx" and "jsxFactory" fields to compilerOptions, and be sure to include "tsx" files to your tsc config. Files that use JSX need to have the file extension of "tsx".

```json
    {
        "compilerOptions" {
            "jsx": "react",
            "jsxFactory": "jsxInTTPG",
            "jsxFragmentFactory": "jsxFrag",
            /* ... other compilerOptions ... */
        },
        "include": ["./src/**/*.tsx", /* other includes */]
    },

```

additionally, you'll need to add this import at the top of any file that uses JSX

`import { jsxInTTPG } from "jsx-in-ttpg";`

## adding JSX to a UIElement or ScreenUIElement or a vanilla Widget

use the provided `render` function to ensure a JSX tag is a Widget. The top-level JSX tag must be a vanilla widget (or a string or array string, since jsxInTTPG will wrap a lone string in a `<text>` widget automagically). This could also be a custom component, so long as any nested components resolve to a structure with a top-level widget.

```tsx
import { render, jsxInTTPG } from "jsx-in-ttpg";

const ui = new UIElement();
/* do stuff to set up ui element */
ui.widget = render(<text>Hello World</text>);
refObject.addUI(ui);
```

in instances where you need to set a new widget, or add a child, or if you want to mix-n-match JSX with vanilla TTPG elements, you can make use of the `render()` function in the same way:

```tsx
const layoutBox = new LayoutBox();

layoutBox.setChild(render(<text>some text</text>));
```

## Fragments

a custom component should always return a single JSXNode (or a primitive, null, etc, etc). If it turns out that you need to return multiple elements, wrap the returned elements in a fragment `<>{...}</>`. You will need to `import {jsxFrag} from 'jsx-in-ttpg'` to do so

```tsx
import { render, jsxInTTPG, jsxFrag } from "jsx-in-ttpg";

const MyComponent = () => {
    return (
        <>
            <horizontalbox>
                <text>Hello</text>
                <text>World</text>
            </horizontalbox>
            <horizontalbox>
                <richtext>Some fancy [b]bolded[/b] text</richtext>
            </horizontalbox>
        </>
    );
};

const ui = new UIElement();

ui.widget = render(
    <layout>
        <verticalbox>
            <MyComponent />
        </verticalbox>
    </layout>
);

refObject.addUI(ui);
```

# Syntax

Every Tabletop Playground widget is resprestented in a JSX intrinsic element with certain attributes that function as function calls or property setters for that widget.

-   Canvas: `<canvas>`
-   ImageWidget: `<image>`
-   ImageButton: `<imagebutton>`
-   ImageBorder: `<imageborder>`
-   ContentButton: `<contentbutton>`
-   Border: `<border>`
-   HorizontalBox: `<horizontalbox>`
-   VerticalBox: `<verticalbox>`
-   LayoutBox: `<layout>`
-   Text: `<text>`
-   Button: `<button>`
-   CheckBox: `<checkbox>`
-   MultilineTextBox: `<textarea>`
-   ProgressBar: `<progressbar>`
-   RichText: `<richtext>`
-   SelectionBox: `<select>`
-   Slider: `<slider>`
-   TextBox: `<input>`
-   WebBrowser: `<browser>`
-   WidgetSwitcher: `<switch>`

## Attributes

several function calls, event handlers, or properties of TTPG widgets are available as attributes on the JSX element.

Note that boolean-type attributes don't require you to put the actual true/false value to have that value be "true" - for example `<button disabled>Some Text</button>` is equivilent to `<button disabled={true}>Some Text</button>`. (this is why certain properties are kind of the "inverse" of what you find in vanilla TTPG widget syntax, such as "disabled" vs "setEnabled" and "hidden" vs "setVisible")

### Common Attributes

-   `disabled` - `optional boolean` - equivilent to "setEnabled(!disabled)"
-   `hidden` - `optional boolean` - equivilent to "setVisible(!hidden)";
-   `ref` - `optional RefObject<T>` where T is the widget class being used - more on refs later.

#### ImageWidget

```tsx
<image onLoad={() => {}} color={[1, 1, 1, 1]} card={Card} url={"http://..."} src={"someimage.jpg"} srcPackage={"..."} avatar={0} imageMargin={{ horizontal: 0.1, vertical: 0.1 }} />
```

-   `src` - `string`: Equivalent to calling `imageWidget.setImage(src)`.
-   `srcPackage` - `string`: Equivalent to calling `imageWidget.setImage(src, srcPackage)` - you must provide the `src` attribute for the `srcPackage` attribute to have any effect.
-   `url` - `string`: Equivalent to calling `imageWidget.setImage(url)` with a URL - mutually exclusive with `src`/`srcPackage`, `card`, and `avatar`.
-   `card` - `Card`: Equivalent to calling `imageWidget.setSourceCard(...)` - mutually exclusive with `src`/`srcPackage`, `url`, and `avatar`.
-   `avatar` - `number`: Equivalent to calling `imageWidget.setAvatar(slot)` - shows the player avatar for the given slot. Mutually exclusive with `src`/`srcPackage`, `url`, and `card`.
-   `onLoad` - `(image: ImageWidget, filename: string, packageId: string) => void`: Equivalent to calling `imageWidget.onImageLoaded.add(...)`.
-   `color` - `IColor`: Equivalent to calling `imageWidget.setTintColor(...)`.
-   `width` - `number`: Equivalent to calling `imageWidget.setImageSize(width, ...)`.
-   `height` - `number`: Equivalent to calling `imageWidget.setImageSize(..., height)`.
-   `imageMargin` - `{ horizontal: number, vertical: number }`: Equivalent to calling `imageWidget.setImageMargin(...)`. Controls the fraction of the image that is not stretched when the widget is larger than the image.

-   `<image>` takes no children

#### ImageButton

```tsx
<imagebutton onLoad={() => {}} color={[1, 1, 1, 1]} card={Card} url={"http://..."} src={"someimage.jpg"} srcPackage={"..."} avatar={0} onClick={() => {}} />
```

-   `onClick`: Equivalent to `imageButton.onClicked.add(...)`.
-   `src` - `string`: Equivalent to calling `imageButton.setImage(src)`.
-   `srcPackage` - `string`: Equivalent to calling `imageButton.setImage(src, srcPackage)` - you must provide the `src` attribute for the `srcPackage` attribute to have any effect.
-   `url` - `string`: Equivalent to calling `imageButton.setImage(url)` with a URL - mutually exclusive with `src`/`srcPackage`, `card`, and `avatar`.
-   `card` - `Card`: Equivalent to calling `imageButton.setSourceCard(...)` - mutually exclusive with `src`/`srcPackage`, `url`, and `avatar`.
-   `avatar` - `number`: Equivalent to calling `imageButton.setAvatar(slot)` - shows the player avatar for the given slot.
-   `onLoad` - `(image: ImageButton, filename: string, packageId: string) => void`: Equivalent to calling `imageButton.onImageLoaded.add(...)`.
-   `color` - `IColor`: Equivalent to calling `imageButton.setTintColor(...)`.
-   `width` - `number`: Equivalent to calling `imageButton.setImageSize(width, ...)`.
-   `height` - `number`: Equivalent to calling `imageButton.setImageSize(..., height)`.
-   `imageMargin` - `{ horizontal: number, vertical: number }`: Equivalent to calling `imageButton.setImageMargin(...)`.

-   `<imagebutton>` takes no children

#### ImageBorder

An image that acts as a border/background around a child widget — like `<border>` but with a custom image skin.

```tsx
<imageborder src={"frame.png"} color={[1, 1, 1, 1]} mouseTransparent={false}>
    <text>Hello</text>
</imageborder>
```

-   `src` - `string`: Equivalent to calling `imageBorder.setImage(src)`.
-   `srcPackage` - `string`: Equivalent to calling `imageBorder.setImage(src, srcPackage)`.
-   `url` - `string`: Equivalent to calling `imageBorder.setImage(url)` with a URL.
-   `card` - `Card`: Equivalent to calling `imageBorder.setSourceCard(...)`.
-   `avatar` - `number`: Equivalent to calling `imageBorder.setAvatar(slot)`.
-   `color` - `IColor`: Equivalent to calling `imageBorder.setTintColor(...)`.
-   `width` - `number`: Equivalent to calling `imageBorder.setImageSize(width, ...)`.
-   `height` - `number`: Equivalent to calling `imageBorder.setImageSize(..., height)`.
-   `imageMargin` - `{ horizontal: number, vertical: number }`: Equivalent to calling `imageBorder.setImageMargin(...)`.
-   `mouseTransparent` - `boolean`: Equivalent to calling `imageBorder.setMouseTransparent(...)`.

-   `<imageborder>` can take a single widget as a child.

#### Border

```tsx
<border ref={borderRef} color={[1, 0, 0, 1]} padding={4} mouseTransparent={false}>
    <text>"Hello, world!"</text>
</border>
```

-   `color` - `IColor`: Equivalent to calling `border.setColor(...)`.
-   `padding` - `number | { left?: number, right?: number, top?: number, bottom?: number }`: Equivalent to calling `border.setPadding(...)`. If a single number, it is applied to all four sides. Defaults to 2px per side.
-   `mouseTransparent` - `boolean`: Equivalent to calling `border.setMouseTransparent(...)`.

-   `<border>` can take strings or a single widget as children.

#### Canvas

The canvas has no additional attributes. However, canvases take an atypical child function. You can have more than one. This is so you can set the x, y, width, and height inline.

```tsx
<canvas>
    {canvasChild({ x: 0, y: 0, width: 100, height: 100 }, <button>SomeText</button>)}
    {canvasChild({ x: 200, y: 0, width: 100, height: 100, anchorX: 0.5, anchorY: 0.5 }, <button>Centered</button>)}
</canvas>
```

The `canvasChild` helper accepts the following position options:

-   `x` - `number`: X coordinate in pixels.
-   `y` - `number`: Y coordinate in pixels.
-   `width` - `number`: Width of the child on the canvas in pixels.
-   `height` - `number`: Height of the child on the canvas in pixels.
-   `anchorX` - `number` (optional): Horizontal anchor point. `0` = left edge at x, `0.5` = center at x, `1` = right edge at x. Default: `0`.
-   `anchorY` - `number` (optional): Vertical anchor point. `0` = top edge at y, `0.5` = center at y, `1` = bottom edge at y. Default: `0`.

-   `<canvas>` can take multiple `canvasChild` calls as children. The second argument of `canvasChild` can be a string or a single widget.

#### LayoutBox

```tsx
<layout halign={HorizontalAlignment.Center} valign={VerticalAlignment.Middle} padding={{ left: 10, right: 10, top: 5, bottom: 5 }}>
    <image src="avatar.jpg" />
</layout>
```

-   `valign` - `VerticalAlignment`: Equivalent to calling `layoutBox.setVerticalAlignment(...)`.
-   `halign` - `HorizontalAlignment`: Equivalent to calling `layoutBox.setHorizontalAlignment(...)`.
-   `padding` - `number | { left?: number, right?: number, top?: number, bottom?: number }`: Equivalent to calling `layoutBox.setPadding(...)` if a single number is used, it is applied to all four directions.
-   `maxHeight` - `number`: Equivalent to calling `layoutBox.setMaximumHeight(...)`.
-   `minHeight` - `number`: Equivalent to calling `layoutBox.setMinimumHeight(...)`.
-   `height` - `number`: Equivalent to calling `layoutBox.setOverrideHeight(...)`.
-   `maxWidth` - `number`: Equivalent to calling `layoutBox.setMaximumWidth(...)`.
-   `minWidth` - `number`: Equivalent to calling `layoutBox.setMinimumWidth(...)`.
-   `width` - `number`: Equivalent to calling `layoutBox.setOverrideWidth(...)`.

-   `<layout>` can take strings or a single widget as children.

#### VerticalBox

VerticalBox (as well as the HorizontalBox) can take a special function child, much like Canvas. Unlike Canvas, however, it's not required. the first parameter of boxChild is the "weight" and the second is the Widget (or string) that will be that child.

```tsx
<verticalbox gap={10} halign={HorizontalAlignment.Left} valign={VerticalAlignment.Middle}>
    <text>"Hello!"</text>
    {boxChild(3, <button>Some Button</button>)}
    <image src="image1.jpg" />
</verticalbox>
```

-   `gap` - `number`: Equivalent to calling `verticalBox.setChildDistance(...)`.
-   `valign` - `VerticalAlignment`: Equivalent to calling `verticalBox.setVerticalAlignment(...)`.
-   `halign` - `HorizontalAlignment`: Equivalent to calling `verticalBox.setHorizontalAlignment(...)`.

-   `<verticalbox>` can take strings, any number of widgets, or the special {boxChild(1, <...>)} function.

#### HorizontalBox

```tsx
<horizontalbox ref={hboxRef} disabled={false} hidden={false} gap={10} halign={HorizontalAlignment.Left} valign={VerticalAlignment.Middle}>
    <image src="image1.jpg" />
    <text>"Hello!"</text>
</horizontalbox>
```

-   `gap` - `number`: Equivalent to calling `verticalBox.setChildDistance(...)`.
-   `valign` - `VerticalAlignment`: Equivalent to calling `verticalBox.setVerticalAlignment(...)`.
-   `halign` - `HorizontalAlignment`: Equivalent to calling `verticalBox.setHorizontalAlignment(...)`.

-   `<horizontalbox>`, like `<verticalbox>`, can take strings, any number of widgets, or the special {boxChild(1, <...>)} function.

#### ContentButton

```tsx
<contentbutton
    ref={buttonRef}
    disabled={false}
    hidden={false}
    onClick={(button, player) => {
        /* Click handler */
    }}
>
    <image src="button_icon.png" />
</contentbutton>
```

-   `onClick` - `(button: ContentButton, player: Player) => void`: Equivalent to adding a click event handler using `onClicked.add(...)`.
-   `regularColor` - `IColor`: Equivalent to calling `contentButton.setRegularColor(...)`. Background color when not pressed or highlighted.
-   `pressedColor` - `IColor`: Equivalent to calling `contentButton.setPressedColor(...)`. Background color when pressed.
-   `highlightedColor` - `IColor`: Equivalent to calling `contentButton.setHighlightedColor(...)`. Background color when highlighted.

-   `<contentbutton>` can take strings or a single widget as children.

#### Text

```tsx
<text ref={textRef} disabled={false} hidden={false} bold={true} italic={false} size={18} color={[1, 0, 0, 1]} wrap={true} justify={TextJustification.Center}>
    Sample text content.
</text>
```

-   `bold` - `boolean`: Equivalent to calling `text.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `text.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `text.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `text.setTextColor(...)`.
-   `wrap` - `boolean`: Equivalent to calling `text.setAutoWrap(...)`.
-   `justify` - `TextJustification`: Equivalent to calling `text.setJustification(...)`.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<text>` obviously takes a string as a child

#### Button

```tsx
<button
    ref={buttonRef}
    disabled={false}
    hidden={false}
    bold={true}
    italic={false}
    size={18}
    color={[1, 0, 0, 1]}
    onClick={(button, player) => {
        /* Click handler */
    }}
>
    Click Me!
</button>
```

-   `bold` - `boolean`: Equivalent to calling `button.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `button.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `button.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `button.setTextColor(...)`.
-   `onClick` - `(button: Button, player: Player) => void`: Equivalent to adding a click event handler using `onClicked.add(...)`.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<button>` can take a string as a child

#### CheckBox

```tsx
<checkbox
    ref={checkboxRef}
    disabled={false}
    hidden={false}
    bold={true}
    italic={false}
    size={18}
    color={[1, 0, 0, 1]}
    onChange={(checkbox, player, state) => {
        /* Change handler */
    }}
    checked={true}
    label="Check me!"
/>
```

-   `bold` - `boolean`: Equivalent to calling `checkbox.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `checkbox.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `checkbox.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `checkbox.setTextColor(...)`.
-   `onChange` - `(checkbox: CheckBox, player: Player, state: boolean) => void`: Equivalent to adding a change event handler using `onCheckStateChanged.add(...)` but will only trigger on user input, not on programmatic input.
-   `onChangeActual` - `(checkbox: CheckBox, player: Player | undefined, state: boolean) => void`: Equivalent to adding a change event handler using `onCheckStateChanged.add(...)`.
-   `checked` - `boolean`: Equivalent to calling `checkbox.setIsChecked(...)`.
-   `label` - `string` or `string[]`: Equivalent to setting the checkbox label using `setText(...)`.
-   `checkedColor` - `IColor`: Equivalent to calling `checkbox.setCheckedColor(...)`. Color of the box when checked.
-   `checkedHighlightedColor` - `IColor`: Equivalent to calling `checkbox.setCheckedHighlightedColor(...)`. Color of the box when checked and hovered.
-   `uncheckedColor` - `IColor`: Equivalent to calling `checkbox.setUncheckedColor(...)`. Color of the box when unchecked.
-   `uncheckedHighlightedColor` - `IColor`: Equivalent to calling `checkbox.setUncheckedHighlightedColor(...)`. Color of the box when unchecked and hovered.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<checkbox>` takes no children

#### MultilineTextBox

```tsx
<textarea
    ref={textareaRef}
    disabled={false}
    hidden={false}
    bold={true}
    italic={false}
    size={18}
    color={[1, 0, 0, 1]}
    onChange={(element, player, text) => {
        /* Change handler */
    }}
    onCommit={(element, player, text) => {
        /* Commit handler */
    }}
    maxLength={100}
    transparent={false}
/>
```

-   `bold` - `boolean`: Equivalent to calling `multilineTextBox.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `multilineTextBox.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `multilineTextBox.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `multilineTextBox.setTextColor(...)`.
-   `onChange` - `(element: MultilineTextBox, player: Player, text: string) => void`: Equivalent to adding a change event handler using `onTextChanged.add(...)` but will only trigger on user interaction, not programatic interaction.
-   `onChangeActual` - `(element: MultilineTextBox, player: Player | undefined, text: string) => void`: Equivalent to adding a change event handler using `onTextChanged.add(...)`.
-   `onCommit` - `(element: MultilineTextBox, player: Player, text: string) => void`: Equivalent to adding a commit event handler using `onTextCommitted.add(...)` but will only trigger on user interaction, not programatic interaction.
-   `onCommitActual` - `(element: MultilineTextBox, player: Player | undefined, text: string) => void`: Equivalent to adding a commit event handler using `onTextCommitted.add(...)`.
-   `maxLength` - `number`: Equivalent to setting the maximum length of the text using `setMaxLength(...)`.
-   `transparent` - `boolean`: Equivalent to calling `multilineTextBox.setBackgroundTransparent(...)`.
-   `wrap` - `boolean`: Equivalent to calling `multilineTextBox.setAutoWrap(...)`.
-   `backgroundColor` - `IColor`: Equivalent to calling `multilineTextBox.setBackgroundColor(...)`.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<textarea>` can take a string as a child

#### ProgressBar

```tsx
<progressbar ref={progressbarRef} disabled={false} hidden={false} bold={true} italic={false} wrap={true} size={18} color={[1, 0, 0, 1]} value={50} label="Loading..." />
```

-   `bold` - `boolean`: Equivalent to calling `progressBar.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `progressBar.setItalic(...)`.
-   `wrap` - `boolean`: Equivalent to calling `progressBar.setWrap(...)`.
-   `size` - `number`: Equivalent to calling `progressBar.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `progressBar.setTextColor(...)`.
-   `value` - `number`: Equivalent to calling `progressBar.setProgress(...)`.
-   `label` - `string` or `string[]`: Equivalent to setting the progress bar label using `setText(...)`.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<progressbar>` takes no children

#### RichText

```tsx
<richtext ref={richtextRef} disabled={false} hidden={false} bold={true} italic={false} size={18} color={[1, 0, 0, 1]} wrap={true} justify={TextJustification.Center}>
    This is a sample [b]rich[/b] text.
</richtext>
```

-   `bold` - `boolean`: Equivalent to calling `richText.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `richText.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `richText.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `richText.setTextColor(...)`.
-   `wrap` - `boolean`: Equivalent to calling `richText.setAutoWrap(...)`.
-   `justify` - `TextJustification`: Equivalent to calling `richText.setJustification(...)`.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<richtext>` can take a string as it's child.

#### SelectionBox (Select)

```tsx
<select
    ref={selectRef}
    disabled={false}
    hidden={false}
    bold={true}
    italic={false}
    size={18}
    color={[1, 0, 0, 1]}
    onChange={(element, player, index, option) => {
        /* Change handler */
    }}
    value="option2"
    options={["option1", "option2", "option3"]}
/>
```

-   `bold` - `boolean`: Equivalent to calling `selectionBox.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `selectionBox.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `selectionBox.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `selectionBox.setTextColor(...)`.
-   `onChange` - `(element: SelectionBox, player: Player, index: number, option: string) => void`: Equivalent to adding a change event handler using `onSelectionChanged.add(...)` but will only trigger on user interaction, not programatic interaction.
-   `onChangeActual` - `(element: SelectionBox, player: Player | undefined, index: number, option: string) => void`: Equivalent to adding a change event handler using `onSelectionChanged.add(...)`.
-   `value` - `string`: Equivalent to setting the selected option using `setSelectedOption(...)`.
-   `options` - `string[]`: An array of available options for the selection box.
-   `boxColor` - `IColor`: Equivalent to calling `selectionBox.setBoxColor(...)`. Color of the box when not highlighted.
-   `boxHighlightedColor` - `IColor`: Equivalent to calling `selectionBox.setBoxHighlightedColor(...)`. Color of the box when highlighted.
-   `itemHighlightedColor` - `IColor`: Equivalent to calling `selectionBox.setItemHighlightedColor(...)`. Color of a hovered item in the dropdown.
-   `itemSelectedColor` - `IColor`: Equivalent to calling `selectionBox.setItemSelectedColor(...)`. Color of the selected item.
-   `itemSelectedHighlightedColor` - `IColor`: Equivalent to calling `selectionBox.setItemSelectedHighlightedColor(...)`. Color of the selected item when hovered.
-   `backgroundColor` - `IColor`: Equivalent to calling `selectionBox.setBackgroundColor(...)`. Background color of the dropdown items.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<select>` takes no children

#### Slider

```tsx
<slider
    ref={sliderRef}
    disabled={false}
    hidden={false}
    bold={true}
    italic={false}
    size={18}
    color={[1, 0, 0, 1]}
    min={0}
    value={50}
    max={100}
    step={1}
    onChange={(element, player, value) => {
        /* Change handler */
    }}
    inputWidth={50}
    font="Arial"
    fontPackage="main"
/>
```

-   `bold` - `boolean`: Equivalent to calling `slider.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `slider.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `slider.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `slider.setTextColor(...)`.
-   `min` - `number`: Equivalent to setting the minimum value using `setMinValue(...)`.
-   `value` - `number`: Equivalent to setting the current value using `setValue(...)`.
-   `max` - `number`: Equivalent to setting the maximum value using `setMaxValue(...)`.
-   `step` - `number`: Equivalent to setting the step size using `setStepSize(...)`.
-   `onChange` - `(element: Slider, player: Player, value: number) => void`: Equivalent to adding a change event handler using `onValueChanged.add(...)` but will only trigger on user interaction, not programatic interaction.
-   `onChangeActual` - `(element: Slider, player: Player | undefined, value: number) => void`: Equivalent to adding a change event handler using `onValueChanged.add(...)`.
-   `inputWidth` - `number`: Equivalent to setting the width of the input box using `setTextBoxWidth(...)`.
-   `sliderColor` - `IColor`: Equivalent to calling `slider.setSliderColor(...)`. Background color of the slider track.
-   `sliderHighlightedColor` - `IColor`: Equivalent to calling `slider.setSliderHighlightedColor(...)`. Background color of the slider track when highlighted.
-   `textBoxBackgroundColor` - `IColor`: Equivalent to calling `slider.setTextBoxBackgroundColor(...)`. Background color of the numeric input box.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<slider>` takes no children

#### TextBox

```tsx
<input
    size={18}
    color={[1, 0, 0, 1]}
    onChange={(element, player, text) => {
        /* Change handler */
    }}
    onCommit={(element, player, text, hardCommit) => {
        /* Commit handler */
    }}
    maxLength={100}
    transparent={false}
    selectOnFocus={true}
    value="Initial Value"
    type="string"
    font="Arial"
    fontPackage="main"
/>
```

-   `bold` - `boolean`: Equivalent to calling `textBox.setBold(...)`.
-   `italic` - `boolean`: Equivalent to calling `textBox.setItalic(...)`.
-   `size` - `number`: Equivalent to calling `textBox.setFontSize(...)`.
-   `color` - `[number, number, number, number]` or `Color`: Equivalent to calling `textBox.setTextColor(...)`.
-   `onChange` - `(element: TextBox, player: Player, text: string) => void`: Equivalent to adding a change event handler using `onTextChanged.add(...)` but will only trigger on user interaction, not programatic interaction.
-   `onChangeActual` - `(element: TextBox, player: Player | undefined, text: string) => void`: Equivalent to adding a change event handler using `onTextChanged.add(...)`.
-   `onCommit` - `(element: TextBox, player: Player, text: string, hardCommit: boolean) => void`: Equivalent to adding a commit event handler using `onTextCommitted.add(...)` but will only trigger on user interaction, not programatic interaction.
-   `onCommitActual` - `(element: TextBox, player: Player | undefined, text: string, hardCommit: boolean) => void`: Equivalent to adding a commit event handler using `onTextCommitted.add(...)`.
-   `maxLength` - `number`: Equivalent to setting the maximum length of the text using `setMaxLength(...)`.
-   `transparent` - `boolean`: Equivalent to calling `textBox.setBackgroundTransparent(...)`.
-   `selectOnFocus` - `boolean`: Equivalent to calling `textBox.setSelectTextOnFocus(...)`.
-   `value` - `string`: Equivalent to setting the initial value using `setText(...)`.
-   `type` - `"string" | "float" | "positive-float" | "integer" | "positive-integer"`: Equivalent to setting the input type using `setInputType(...)` but with a string argument instead of numeric arguments.
-   `backgroundColor` - `IColor`: Equivalent to calling `textBox.setBackgroundColor(...)`.
-   `font` - `string`: Equivalent to setting the font using `setFont(...)`.
-   `fontPackage` - `string`: Equivalent to setting the font package using `setFont(...)` with a package specifier.

-   `<input>` takes no children

#### WebBrowser

```tsx
<browser
    ref={browserRef}
    url={"https://example.com"}
    onChange={(el, url) => { /* URL changed */ }}
    onLoadStart={(el) => { /* started loading */ }}
    onLoadFinish={(el, success) => { /* finished loading */ }}
/>
```

-   `url` - `string`: Equivalent to calling `webBrowser.setURL(...)`.
-   `onChange` - `(el: WebBrowser, url: string) => void`: Equivalent to `webBrowser.onURLChanged.add(...)`.
-   `onLoadStart` - `(el: WebBrowser) => void`: Equivalent to `webBrowser.onLoadStarted.add(...)`.
-   `onLoadFinish` - `(el: WebBrowser, success: boolean) => void`: Equivalent to `webBrowser.onLoadFinished.add(...)`.

-   `<browser>` takes no children

#### WidgetSwitcher

Displays one child widget at a time, switching between them by index or widget reference.

```tsx
<switch ref={switchRef} value={0}>
    <text>Page One</text>
    <text>Page Two</text>
    <image src="page3.png" />
</switch>
```

-   `value` - `number | Widget`: Sets the active child. A number selects by index (equivalent to `widgetSwitcher.setActiveIndex(...)`); a Widget reference selects by instance (equivalent to `widgetSwitcher.setActiveWidget(...)`).

-   `<switch>` can take any number of widgets as children.

# Extendable Component-esque functions

You can make your own "components" that you can re-use throughout your code. I've re-used the same convention that React/Typescript uses: built-in widgets are all lowercase. Custom components must start with an Uppercase letter. Note the below: "RobPanel" vs "verticalbox".

```tsx
// RobPanel can be used anywhere I want this style of panel - with some forward thinking, it can be made more abstract and re-usable, if one wanted to.

const RobPanel = (props: { children?: SingleNode; title: TextNode; onClose?: () => void }) => {
    return (
        <border color={[0, 0, 0, 1]}>
            <verticalbox>
                <border color={[0.125, 0.125, 0.125, 1]}>
                    <horizontalbox valign={VerticalAlignment.Center}>
                        {boxChild(1, <text justify={TextJustification.Center}>{props.title}</text>)}
                        <button onClick={props.onClose}>Close</button>
                    </horizontalbox>
                </border>
                {boxChild(1, props.children)}
            </verticalbox>
        </border>
    );
};

const element = new UIElement();
element.widget = render(<RobPanel title={"My Model"}>Hi There</RobPanel>);

refObject.addUI(element);
```

# Using Refs

JSX is only used to instantiate a widget. It does not take into account any changes you make to the widget inline through some state. For those who are familiar with JSX in the context of React or simiar, this will be jarring, no doubt. In order to programmatically access and alter a deeply nested widget, you can pass in a ref object into the ref attribute of an element.

To do this, call the provided `useRef()` function to generate a ref object. Once the widget has been instantiated, you can access the Widget directly using `refObj.current`. see the below.

if the widget hasn't been instantiated yet, the `ref.current` value will be `null`.

There is a trap here, however. It's important that if you are done with a certain widget, you clear the ref, otherwise the widget may not get properly garbage collected. To do this, call `refObj.clear()`. additionally, you can pass the same refObject to a new element to recyle it if you're no need a reference to the previous widget.

## Example with useRef

```tsx
const imageRef = useRef<ImageWidget>();
const layoutRef = useRef<LayoutBox>();

const checkRef = () => {
    console.log(imageRef.current);
    if (imageRef.current) {
        console.log(imageRef.current.getTintColor());
    }
};

element.widget = render(
    <border color={[0, 0, 0, 1]}>
        <verticalbox gap={10}>
            <layout maxWidth={240}>
                <image ref={imageRef} url={"https://raw.githubusercontent.com/RobMayer/TTSLibrary/master/ads/offworldcolonies_h.jpg"} />
            </layout>
            <horizontalbox>
                <button onClick={checkRef}>Check</button>
            </horizontalbox>
        </verticalbox>
    </border>
);

refObject.addUI(element);
```

you can also just keep a reference to the widget the old-fashioned way, too, but I find it easier to keep the widget in the right place in the hierarchy rather than scattering discreet widgets around the script.

```tsx
const layoutRef = useRef<LayoutBox>();

const imageElement = render(<image url={"https://raw.githubusercontent.com/RobMayer/TTSLibrary/master/ads/offworldcolonies_h.jpg"} />);

const checkRef = () => {
    console.log(imageElement);
    console.log(imageElement.getTintColor());
};

element.widget = render(
    <border color={[0, 0, 0, 1]}>
        <verticalbox gap={10}>
            <layout maxWidth={240}>{imageElement}</layout>
            <horizontalbox>
                <button onClick={checkRef}>Check</button>
            </horizontalbox>
        </verticalbox>
    </border>
);

refObject.addUI(element);
```
