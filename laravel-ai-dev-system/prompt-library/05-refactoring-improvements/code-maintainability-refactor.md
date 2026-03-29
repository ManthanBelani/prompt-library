# Code Maintainability Refactor

## What This Does
Cleans up messy code by improving naming, removing complexity, adding type hints, eliminating magic values, and deleting dead code. Makes code that's easy for anyone to understand and modify without extensive documentation.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I have code that's hard to understand and maintain. Here's what needs cleaning up:

```php
[[EXAMPLE: paste the code that's messy - a method, class, or whole file]]
```

What it does:

[[EXAMPLE: describe what this code is supposed to accomplish in plain English]]

Specific maintainability problems:

[[EXAMPLE: describe what makes it hard to understand - e.g. "single-letter variables like $d, $s, $t", "method names like process(), execute(), validate() that don't explain what they do", "hardcoded magic numbers like 50000 without explanation", "3+ levels of nested if statements", "100+ line method doing multiple things", "dead code commented out but never removed"]]

Constraints:

[[EXAMPLE: anything that shouldn't change - e.g. "must keep the public API the same", "can't change the return type", "this is called from 10 different places"]]

Please:
1. Identify all the maintainability issues (naming, complexity, types, magic values, dead code)
2. Refactor the code to be clean and understandable
3. Add proper type hints and return types
4. Extract magic numbers/strings to named constants
5. Break long methods into smaller ones
6. Remove all dead code
7. Show before/after metrics

---

## Quick Example

> I've got an OrderProcessor class that's 250 lines and impossible to understand. Variables are single letters ($d, $s, $o), methods are named generically (process, validate, execute), there are hardcoded numbers everywhere, and some code is never called.

```php
<?php

namespace App\Services;

use App\Models\Order;
use App\Models\Product;

class OrderProcessor
{
    private $o;
    private $d = [];
    private $s = 'pending';
    private $t = 0;
    const PM = 100;
    const RT = 3;

    public function process($i)
    {
        if (!$i) return false;

        if (strlen($i->email ?? '') === 0) {
            return false;
        }

        $o = Order::find($i);

        if (!$o) {
            return false;
        }

        // Hardcoded threshold with no explanation
        if ($o->amount > 50000) {
            if ($o->status === 'pending') {
                $o->needs_review = 1;
                $o->save();
            }
        }

        if ($this->v($o)) {
            $this->s($o);
            $this->c($o);
            return true;
        }

        return false;
    }

    // What does this do? No idea
    private function v($o)
    {
        // 30 lines
        return true;
    }

    // And this?
    private function s($o)
    {
        // 40 lines
    }

    // And this?
    private function c($o)
    {
        // 50 lines
    }

    // Unused method
    public function oldMethod()
    {
        // Dead code
    }
}

?>
```

Refactor this to be clean, properly typed, well-named, with constants instead of magic numbers.
```
