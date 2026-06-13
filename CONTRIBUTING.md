# Contributing
This document assumes you are comfortable with github operations like forking projects, adding pull requests, and raising issues.

## Getting Started
To start contributing you must fork the repository, and clone this fork locally.

Then just copy the source code from `source/DrawLib.misa` into Mnemonimov and start editing that (pasting back into the source file), or edit `DrawLib.misa` directly in a text editor of your choice.

## Submitting a pull request
After you have written your changes to your forked repository, submit a pull request on the main DrawLib repository. To do this, go to the 'Pull requests' tab, and click the new pull request button.

Try to give your pull request a descriptive title. E.g 'Add DrawCircle' and not 'Added drawing functions'. These will have a stronger likelyhood of being accepted.

After submitting, it will be reviewed and merged into the library. This might take a while, as I have to manually review the code, but it will usually be within a few weeks.

## Convention
As well as all convention outlined in `CONVENTION.md`, you should also follow this contributing convention:

**Drawing**
- Assume x values increase going to the right, and y values increase going down.

- Assume pixel-centres have integer coordinates.

**Code**

- For most functions, you will use a fill colour. Use the Luma value inside of `State.FillColour`

- Do not edit memory of other functions. This could be the physical code, or areas of memory reserved above the function and specified as such.
- Function headers should follow [the inline documentation standard](https://mnemonimov.miraheze.org/wiki/Recommended_Project_Inline_Documentation_Standard) -- Don't worry if you don't understand it, if you specify the functions that don't have documentation in your pull request, then I will manually add it after the pull request.
- temporary registers should not be callee saved, that is instead down to the caller.
- Prefer use of temporary registers over saved registers.
- `vpsh` and `vpop` the saved registers you have used, this includes `ea`, and argument registers that are used, but are not specified in the parameter list.
- Other than that, there's not much convention for your code inside functions. Go crazy.