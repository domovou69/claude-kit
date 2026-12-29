# Scanner

The scanner walks a folder of test code, finds locator literals, hands them to the converter and writes the
results back. Most users meet the converter through the scanner, so its mistakes are the converter's mistakes.

## Finding literals

- A cheap pre-filter first (for XPath: the string starts with `//`, `(//`, `/` plus a step, or `.//`), so URLs and
  prose are left alone. Check that the filter does not drop real forms: `(//X)[last()]`, absolute paths from a
  recorder, `.//X`.
- Unescape the host literal (JSON, Java, Python, JS template) before converting; re-escape for the same host
  literal when writing back. `\"` inside a JSON or Java string must not close the value.
- Keep dynamic parts as they are: `%s` / `%d`, `{0}` / `{name}`, `${x}`, `$x`, concatenation. Convert only when the
  pieces join into one literal value, and warn when a runtime value could break the target syntax (a quote, a
  trailing backslash). See "Runtime values" below.
- Platform detection: `ignored`, `other-platform` for locators of the other platform (other platform's type names, `ios:` / `android:` keys).
  Mixed web and mobile repositories are the user's call; say so in the README rather than guess.

## The strategy call around the literal

**A converted string inside a call that still says "XPath" is a broken locator.** The first scanner rewrote the
string in `AppiumBy.xpath("…")`, `(By.XPATH, '…')` and `@…FindBy(xpath = "…")`, and the strategy stayed XPath.

Two safe options; pick one per call kind and test it:

1. **Rewrite the strategy and the string together** where the call is recognized.
2. **Leave the string untouched** and report the record with `blocked` (`call-not-supported`) and the marker found.

```js
// Per-language markers that must end right before the opening quote (they may sit on an earlier line).
const XPATH_STRATEGY = [
  { lang: 'java',   re: /\b(?:AppiumBy|By|MobileBy)\.xpath\(\s*$/ },
  { lang: 'java',   re: /\bxpath\s*=\s*$/ },                       // @AndroidFindBy / @iOSXCUITFindBy
  { lang: 'python', re: /\b(?:AppiumBy|By|MobileBy)\.XPATH\s*,\s*$/ },
  { lang: 'ruby',   re: /:xpath\s*,\s*$/ },
  { lang: 'csharp', re: /\bMobileBy\.XPath\(\s*$/ },
];
function strategyBefore(text, quoteIndex) {
  const head = text.slice(Math.max(0, quoteIndex - 200), quoteIndex);
  return XPATH_STRATEGY.find(m => m.re.test(head)) ?? null;
}
```

- Verify each marker against the client library sources, not from memory.
- Bare strings with a framework convention (`$('…')`, a `{ ios: '…' }` map) may convert; data files and unknown
  calls are reported with the suggested target, not written.
- Know which element the call uses: a form that is right for the first element only is exact in `findElement` and
  close in `findElements` or an unknown call ([outcomes](outcomes.md)).

### The string is not the whole argument

"A strategy call right before the quote" is not enough. A released converter wrote each row to the file:

| Source | What went wrong | Rule |
| --- | --- | --- |
| `(By.XPATH, "//a" if x else "//b")`, `"//a" or other`, `"//a" \|\| other`, `"//a" ?? other` | The call and the first string are rewritten, the other value stays XPath | Read on to the `,` or the bracket that ends the argument; anything but a format call → `blocked`, `call-not-supported` |
| `By.xpath(String.format("//a[@b='%s']", v) + "/c")` | An XPath tail is added to the new locator | More text after the format call → `unreadable-string` |
| `By.xpath(x ? '//a' : '//b')`, `By.xpath(custom \|\| '//a')`, `{ xpath: x ? '//a' : '//b' }` in JS/TS | No marker right before the quote, so the string is taken for a bare selector and gets a prefix; the strategy stays XPath | Before a bare string gets a prefix, look outward through the brackets for an XPath call |
| `const X = '//a'` … `By.xpath(X)`, in another file too | The constant gets the prefix, the call stays XPath | A first pass over all files collects the names that are passed to an XPath call or joined with a path; such constants are `blocked`, `no-call` |
| `const BASE = '//a'` … `` `${BASE}//b` `` | A prefix in the middle of a joined locator | The same pass |

A statement can go on after the argument without changing it: Ruby `find_element :xpath, '//a' if visible`.

### Runtime values

| Source | What went wrong | Rule |
| --- | --- | --- |
| `"//a[" + i + "]"`, `"//a[%d]"`, `` `//a[${cond}]` `` | A value as a **whole condition** was converted as a boolean test; it is a position when it is a number | `unsupported`: the text does not say which one it is |
| `"//*[@text='{}' and @class='{}']".format(a, b)` | The target puts the class first, so `a` and `b` change places | Compare the order of `%s` / `{}` before and after; a change, or a step written twice, → `blocked`, `string-not-writable` |

## Writing

- Preview by default; `--write` only on request, for a file or a folder. Flags, exit codes and the `--json` report are
  in [outcomes](outcomes.md) "The contract".
- Atomic write (temporary file + rename, keep the file mode); exit code 2 and an `errors` list when a file cannot
  be read or written. Do not follow links out of the folder; leave a file that is not valid UTF-8 alone.
- Read the new string back with the same literal reader before writing it; when it differs, `string-not-writable`.
- Unknown flags are rejected.

## Fixtures

- Run the shared `contract/cases.json` through the scanner in the tests, not by hand.
- Test the scanner by what it **writes**: run `--write` on temporary files and compare the whole file. Records can agree
  with the contract while the file is broken.
- When a scanner bug is fixed, probe every sibling converter with the same input the same day. Bugs travelled with copied
  code, and the fix did not.
- After a rewrite of the scanner, run the whole corpus through the old and the new version and compare the files byte for
  byte.

Keep a few real test files (permissive licenses, recorded in the corpus sources) as scanner contexts, one per
language, with literals inside each strategy call kind. Assert per file: how many literals found, how many inside
a source-strategy call, how many rewritten. When the real-world corpus is harvested, also record **scanner
misses**: literals a person can see that the scanner did not pick up.
