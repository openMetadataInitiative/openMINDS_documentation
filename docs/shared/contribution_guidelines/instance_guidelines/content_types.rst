#######################
Content type guidelines
#######################

The instance library for content types follows the openMINDS ``ContentType`` schema.

To ensure consistency across content type instances, the following additional guidelines apply.

Expected fields
===============

- Each instance contribution must define a ``name``.
- Each instance contribution must document the format externally (``specification``) and/or directly (``description``).
- Where available, reference the ``definingSource`` of the content type.
- Where applicable, reference underlying content types (``isBasedOn``).

Field conventions
=================

Name and identifier
-------------------

- Prefer the media type name registered with `IANA`_ where an exact match exists.
- Otherwise, use an established media type name from another authoritative resource.
- If no established media type name exists, follow the openMINDS naming conventions (see below).

Specification and description
-----------------------------

- Reference the official format ``specification`` where publicly available (version-specific where necessary).
- If no public specification is available, provide a sufficiently detailed textual ``description`` of the format.
- Cite external sources when quoting or adapting content.

Defining source
---------------

- Where available, reference the corresponding content type entry in an authoritative resource (e.g., `IANA`_ or `mimetype.io`_).

Underlying content types
------------------------

- Where applicable, reference the parent openMINDS content types (``isBasedOn``).

Naming conventions
==================

If no established media type name exists, follow the openMINDS naming structure inspired by the media type conventions defined in `RFC 6838`_:

``<primary-type>/[<tree>.]<format>[.<qualifier>...][+<suffix>]``

Square brackets indicate optional components. The ellipsis indicates that multiple qualifiers may be specified.

Primary type
------------

- Use a primary type registered with `IANA`_.
- Select the primary type according to the nature and intended interpretation of the content.

.. TODO: Specify the subset of IANA primary types supported by openMINDS and provide criteria for their selection.

Registration tree
-----------------

- Preserve the registration tree for media types with an established name.
- Consider the applicability of the vendor (``vnd.``) and personal (``prs.``) trees according to `RFC 6838`_.
- Avoid introducing new names using the deprecated ``x-`` prefix.

.. TODO: Specify the supported registration trees and the conditions for selecting or omitting a registration tree.

Format
------

- Use the established name or abbreviation of the format.
- Include the vendor or developing organization where necessary to identify the format unambiguously.
- Separate individual name components with dots.

.. TODO: Specify conventions for capitalization, abbreviations, vendor or organization names, and component separators.

Qualifiers
----------

- Include the format version where relevant.
- Include the bitness where relevant.
- Include additional qualifiers only where necessary to distinguish different content types.

.. TODO: Specify supported qualifiers, including version, bitness, and file role, as well as their syntax and order.

Suffix
------

- Use a suffix to indicate the underlying format or structured syntax where applicable.
- Prefer suffixes registered in the `IANA structured syntax suffix registry`_ where applicable.
- Use additional openMINDS-specific suffixes where necessary.

.. TODO: Specify the supported IANA and openMINDS-specific suffixes and define their respective semantics and conditions of use.


.. _IANA: https://www.iana.org/assignments/media-types/
.. _IANA structured syntax suffix registry: https://www.iana.org/assignments/media-type-structured-suffix/
.. _RFC 6838: https://datatracker.ietf.org/doc/html/rfc6838
.. _mimetype.io: https://mimetype.io/all-types
