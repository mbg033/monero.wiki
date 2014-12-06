# simplewallet commands

## Motivation
* Avoid too many top-level commands.
* Consistent behavior.

## Commands

    view
      view balance
      view seed
      view seed_language
        (or seed-language, but seed_language is the attribute name used in JSON data, so perhaps we should use that)
  

    set
      set seed_language

      set mixin <number> # sets default transaction mixin factor

      set fee <amount> # sets default transaction fee

      set balance (you wish!!)

