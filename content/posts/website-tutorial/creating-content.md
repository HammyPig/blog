---
title: "Adding Content to Pages"
date: "2024-09-02"
weight: 6
---

Now that we know how to create and view our pages, let's now explore how to add content to them. This page will show you how to create everything you may want to display on your pages.

## Subheadings

Subheadings are used to divide and group relevant content on a single page. They show up on the right sidebar and can be clicked on to navigate through a page.

```md
## Subheading 1

Text underneath a subheading.

## Subheading 2

Some additional text.
```

## Bold and italics

You can apply different text styles like bold and italics like so:

```md
This is **bold text**. This is *italic text*.
```

<details>
<summary>Result</summary>

This is **bold text**. This is *italic text*.

</details>

## Images

You can add an image by referencing its relative file path:

```md
![text description of image](images/example.png)
```

<details>
<summary>Result</summary>

![text description of image](../images/example.png)

</details>

You may notice that the text description isn't shown in the result. This is because it's usually used by screen reader technology to describe the image to a reader.

## Links

This is how you add a link to some text.

```md
This is [a link](https://example.com) in a sentence.
```

<details>
<summary>Result</summary>

This is [a link](https://example.com) in a sentence.

</details>

## Buttons

If you don't want to use a link, you can instead use a button.

```
:::{button} https://example.com
Button text
:::
```

<details>
<summary>Result</summary>

[Button text](https://example.com)

</details>

## Referencing

You can add sources to your content by using footnote references.

```md
This is an example text with a reference[^reference-title] in it.

[^reference-title]: Reference description (usually a link).
```

<details>
<summary>Result</summary>

This is an example text with a reference[^reference-title] in it.

[^reference-title]: Reference description (usually a link).

</details>

The reference description will be displayed in an auto-generated footnote at the bottom of your page.

## Lists

You can create a list of items:

```md
- Item 1
- Item 2
- Item 3
```

<details>
<summary>Result</summary>

- Item 1
- Item 2
- Item 3

</details>

As well as a numbered variant:

```md
1. Item 1
1. Item 2
1. Item 3
```

<details>
<summary>Result</summary>

1. Item 1
1. Item 2
1. Item 3

</details>

Notice that you don't need to specify specific numbers in the numbered variant, as the correct numbering will be auto-generated on your page.

## Dropdowns

Dropdowns are useful for hiding optional content.

```md
:::{dropdown} Dropdown title
This is a paragraph inside the dropdown.
:::
```

<details>
<summary>Result</summary>

<details>
<summary>Dropdown title</summary>

This is a paragraph inside the dropdown.

</details>

</details>

## Cards

Cards are useful for showing bite-sized information. You can add as many cards as you want. In this example, I added 3.

```md
::::{card-grid}

:::{grid-item-card} Card title
This is a paragraph inside a card.
:::

:::{grid-item-card} Card title 2
This is another paragraph.
:::

:::{grid-item-card} Card title 3
This is another paragraph.
:::

::::
```

<details>
<summary>Result</summary>

- **Card title**: This is a paragraph inside a card.
- **Card title 2**: This is another paragraph.
- **Card title 3**: This is another paragraph.

</details>

## Notes

Add notes to highlight certain information that doesn't exactly fit into your paragraph.

```md
:::{note}
This is noteworthy!
:::
```

<details>
<summary>Result</summary>

> **Note:** This is noteworthy!

</details>
