Marked for Markdown-IT-Py
=========================

This is a plugin for the Python implementation of
`Markdown-IT <https://github.com/executablebooks/markdown-it-py>`_ (a CommonMark
parser) that provides marked text (``<mark>``) via double equals (``==``).

Example usage::

    >>> from markdown_it import MarkdownIt
    >>> from minchin.md_it.marked import marked_plugin
    >>> md = MarkdownIt().use(marked_plugin)
    >>> md.render("I ==marked== this")
    '<p>I <mark>marked</mark> this</p>\\n'
    >>> md.render("this==text\\\\ has\\\\ spaces==")
    '<p>this<mark>text\\ has\\ spaces</mark></p>\\n'

Tests can be run using ``pytest``.

This is ported from hasgeek's Funnel, under the AGPL-3.0 license.
