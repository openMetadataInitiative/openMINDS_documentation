##################
License guidelines
##################

The instance library for licenses follows the openMINDS ``License`` schema.

To ensure consistency across license instances, the following additional guidelines apply.

Expected fields
===============

- Each instance contribution must define a ``fullName``, ``shortName`` and ``legalCode``.
- Where available, provide relevant webpage references (``webpage``).

Field conventions
=================

Name and identifier
-------------------

- Use the `SPDX`_-registered full license name (``fullName``) and license identifier (``shortName``) where available.
- For licenses not listed in `SPDX`_, use the official name and abbreviation specified by the license publisher.
- Preserve the original spelling, capitalization and punctuation.
- Derive the ``"@id"`` label from the ``shortName``.

.. TODO: Specify how to derive the shortName for licenses without an established identifier or abbreviation.

Legal code
----------

- Link directly to the official legal text of the license (version-specific where applicable).
- Do not reference license summaries or interpretations instead of the legal text.

Webpage
-------

- Reference the corresponding `SPDX`_ entry where available.
- Include additional relevant webpages, such as the official license homepage or authoritative license summaries and interpretations.


.. _SPDX: https://spdx.org/licenses/
