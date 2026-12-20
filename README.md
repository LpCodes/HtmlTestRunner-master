# HtmlTestRunner-py3

[![PyPI version](https://img.shields.io/pypi/v/html-testrunner-py3.svg)](https://pypi.org/project/html-testrunner-py3/)
[![PyPI - Downloads](https://img.shields.io/pypi/dm/html-testrunner-py3)](https://pypi.org/project/html-testrunner-py3/)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/html-testrunner-py3.svg)](https://pypi.org/project/html-testrunner-py3/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

HtmlTest runner is a **unittest** test runner that saves test results in human-readable **HTML** files.

This Package was inspired by [`unittest-xml-reporting`](https://pypi.org/project/unittest-xml-reporting/) and [`HtmlTestRunner` by tungwaiyip](https://github.com/tungwaiyip/HTMLTestRunner).

> **Python 3 ready.** This version is updated for Python 3 (3.8+) and published as a new package on PyPI.

---

## 🔗 Fork Chain

[HtmlTestRunner by tungwaiyip](https://github.com/tungwaiyip/HTMLTestRunner)
→ [HtmlTestRunner==1.2.1 by Ordanis Sanchez Suero](https://github.com/oldani/HtmlTestRunner)
→ **[html-testrunner-py3 by LpCodes](https://github.com/LpCodes/HtmlTestRunner-master)**

---

## 📦 Installation

Install from PyPI:

```bash
pip install html-testrunner-py3
```

Or install from source:

```bash
git clone https://github.com/LpCodes/HtmlTestRunner-master.git
cd HtmlTestRunner-master
pip install -e .
```

---

## 🚀 Usage

### With `unittest.main()`

```python
import HtmlTestRunner
import unittest


class TestStringMethods(unittest.TestCase):
    """ Example test for HtmlRunner. """

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')

    def test_isupper(self):
        self.assertTrue('FOO'.isupper())
        self.assertFalse('Foo'.isupper())

    def test_split(self):
        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])
        with self.assertRaises(TypeError):
            s.split(2)

    def test_error(self):
        """ This test should be marked as error one. """
        raise ValueError

    def test_fail(self):
        """ This test should fail. """
        self.assertEqual(1, 2)

    @unittest.skip("This is a skipped test.")
    def test_skip(self):
        """ This test should be skipped. """
        pass


if __name__ == '__main__':
    unittest.main(
        testRunner=HtmlTestRunner.HTMLTestRunner(
            output='reports',
            report_title='Unittest Results'
        )
    )
```

Just import `HtmlTestRunner`, then pass it to `unittest.main` with the `testRunner` keyword.  
Tests will be saved under a `reports/` directory by default (the `output` kwarg controls this).

---

### With Test Suites

```python
from unittest import TestLoader, TestSuite
from HtmlTestRunner import HTMLTestRunner
import ExampleTest
import Example2Test

example_tests = TestLoader().loadTestsFromTestCase(ExampleTest)
example2_tests = TestLoader().loadTestsFromTestCase(Example2Test)

suite = TestSuite([example_tests, example2_tests])

runner = HTMLTestRunner(output='example_suite')
runner.run(suite)
```

---

### Combine Reports into a Single File

By default, separate reports are produced for each `TestCase`. Use `combine_reports=True` to produce one combined report:

```python
import HtmlTestRunner
h = HtmlTestRunner.HTMLTestRunner(combine_reports=True).run(suite)
```

---

### Set a Custom Report Filename

```python
import HtmlTestRunner
h = HtmlTestRunner.HTMLTestRunner(
    combine_reports=True,
    report_name="MyReport",
    add_timestamp=False
).run(suite)
```

---

## 📊 Screenshots

### Console Output

![Console output](https://raw.githubusercontent.com/LpCodes/HtmlTestRunner-master/main/docs/console_output.png)

### Test Result HTML Report

![Test Results](https://raw.githubusercontent.com/LpCodes/HtmlTestRunner-master/main/docs/test_results.gif)

---

## 🎨 Custom Templates

Pass your own template path using the `template` kwarg:

```python
import HtmlTestRunner
h = HtmlTestRunner.HTMLTestRunner(template='path/to/template')
```

Your template must use `jinja2` syntax.

### Available Template Variables

| Variable | Description |
|----------|-------------|
| `title` | Report title (default: `"Unittests Results"`, changeable via `report_title`) |
| `headers` | Dict with `start_time` and `status` for all tests combined |
| `all_results` | Dict of test case names → lists of test result objects |
| `summaries` | Dict of test case names → dicts with `total`, `success`, `failure`, `error`, `skip`, `duration` |

Pass additional variables via `template_args`:

```python
import getpass
import HtmlTestRunner

template_args = {
    "user": getpass.getuser()
}
h = HtmlTestRunner.HTMLTestRunner(
    template='path/to/template',
    template_args=template_args
)
```

Access them in your template with Jinja2 syntax: `{{ user }}`.

See [the default template example](docs/example_template.html).

---

## 🤝 Contributing

Contributions are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

---

## 🙏 Credits

- [Cookiecutter](https://github.com/audreyr/cookiecutter)
- [audreyr/cookiecutter-pypackage](https://github.com/audreyr/cookiecutter-pypackage)
- Original project: [HtmlTestRunner](https://github.com/tungwaiyip/HTMLTestRunner) by **tungwaiyip**
- Python 3 fork: [HtmlTestRunner==1.2.1](https://github.com/oldani/HtmlTestRunner) by **Ordanis Sanchez Suero**
- Maintained by: **[LpCodes](https://github.com/LpCodes)**

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2017, **Ordanis Sanchez Suero**  
Copyright (c) 2026, **LpCodes** (Python 3 modernization)
