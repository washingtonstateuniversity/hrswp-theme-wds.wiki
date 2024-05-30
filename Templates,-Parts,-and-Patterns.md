## Choosing content organization

|            |**Template**   |**Template Part**  |**Pattern**               |**Synced Pattern** |
|------------|---------------|-------------------|--------------------------|-------------------|
|**Use**     |Site structure |Site structure     |Local or site content     |Local content      |
|**Syncing** |Synced         |Synced             |Un-synced                 |Synced             |
|**Example** |Page           |Header             |Call to action            |Contact info       |

## Templates

Templates are basically wrappers for template parts, patterns, and standalone blocks. They provide the overarching structure of each page and are selected conditionally based on the WordPress template loader. They can also be manually selected on page-by-page basis from the editor.

## Template parts

Template parts are sections of content that can be used in templates. Importantly, template parts provide their own element wrapper and updating one will update all instances of it. Use template parts for often-reused template components that:

* Are not located in the content area of a page/post.
* Should sync across the site (change once, change everywhere). If you want to be able to change the content on a per-page basis, then consider using a pattern instead.

They should:

* Prefer placeholder content over hard-coded site content.
* Not include text that should be translated. Put this type of content in patterns and use translation functions.

## Patterns

Patterns are collections of blocks that can be inserted at either the template or post/page content level. Importantly, patterns are not persistent and will **not** sync across instances. They are best for commonly used sections in a page, but are also useful as full-page page layout suggestions and for template sections that require PHP functionality ([with some limitations](https://developer.wordpress.org/themes/patterns/using-php-in-patterns/); pattern PHP triggers on the `init` hook).

In order for a pattern to behave as if its synced it should be placed in a template part, basically as a wrapper.

* **Standard patterns** show up in the editor pattern inserter for users to place wherever they want them in post/page content. They can also be manually added to templates or template parts. Once added they behave like regular blocks. They retain no connection to the pattern and can be changed in any way (depending on [pattern locking](https://developer.wordpress.org/block-editor/how-to-guides/curating-the-editor-experience/block-locking/))
* **Synced patterns** behave like standard patterns and can be placed from the inserter but, unlike standard patterns, when one is edited they updated everywhere on the site. They require a `ref` ID and can only be saved locally so they are not as useful in templating.
* **Contextual patterns** are displayed in the block transform menu as options to convert a block or set of blocks into a defined pattern. The content of the block(s) is preserved in the content of the pattern. WPEngine has a good article about [how contextual patterns can work](https://wpengine.com/builders/wordpress-contextual-patterns/).
* **Page patterns** appear in a modal that appears when a user creates a new page. They allow defining a full set of blocks that make a predefined page layout. Users can choose to start from scratch, but a page layout can provide a consistent starting point. They can also be tied to a specific post type.
* **Post type patterns** only appear as an option on the defined post type. These can be combined with page patterns to provide layouts tuned to specific post types.
* **Hidden patterns** do not show up as an option in the editor. They must be added programmatically but are useful for components that shouldn't be directly used by users but that should _not_ sync and/or require PHP.

## Links

* [Templates - WP Developer Resources](https://developer.wordpress.org/themes/templates/templates/)
* [Template Parts - WP Developer Resources](https://developer.wordpress.org/themes/templates/template-parts/)
* [Block Template Parts - 10up Gutenberg Best Practices](https://gutenberg.10up.com/reference/Themes/block-template-parts)
* [Patterns - WP Block Editor Handbook](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-patterns/)
* [Introduction to Patterns - WP Developer Resources](https://developer.wordpress.org/themes/patterns/introduction-to-patterns/)
* [Block Patterns - 10up Gutenberg Best Practices](https://gutenberg.10up.com/reference/Blocks/block-patterns)
* [Patterns and Block Locking - WP Developer Resources](https://developer.wordpress.org/themes/patterns/patterns-and-block-locking/)
* [Synced Patterns - WP Documentation](https://wordpress.org/documentation/article/reusable-blocks/)