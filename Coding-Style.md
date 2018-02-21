The coding style in RenderDoc is largely dictated by [clang-format](Code-formatting-(using-clang-format)) and so in most cases running clang-format will ensure the code is styled as expected.

Try to match the code that you're modifying if you're just making a small change, and don't mix and match wildly different styles in the same place.

I reserve the right to ask for some reformatting if something bugs me in a pull request :smile:.

A few notes:

* Avoid using `auto`, `nullptr` or other unnecessary modern C++ features.
* If an `if` or `else` requires braces, add braces to all cases, rather than leaving one 'bare' without braces and another with braces.
* Put OS-specific functionality in the relevant OS implementations. Most code should be agnostic.
* Strings are always UTF-8, everywhere, unless they are wide strings which are only used for windows compatibility. Plain char* byte strings should be used everywhere in non-OS specific code, and are always treated as UTF-8 (never assume a string will be plain ASCII).