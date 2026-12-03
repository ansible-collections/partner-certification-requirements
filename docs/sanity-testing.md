# Sanity testing requirements

Collections must pass `ansible-test sanity` checks for certification.

## Python boilerplate

The `future-import-boilerplate` and `metaclass-boilerplate` sanity tests apply only to collections that support Python 2.7 on managed nodes.
`ansible-test` assumes a collection supports Python 2.7 until the collection declares a minimum Python version in `tests/config.yml`, as described in [Python version support](#python-version-support).

When these tests apply, every non-empty `.py` file in the following directories must include the standard boilerplate:

- `plugins/modules/`
- `plugins/module_utils/`
- `tests/unit/plugins/modules/`
- `tests/unit/plugins/module_utils/`
- `tests/integration/targets/*/library/`

```python
from __future__ import absolute_import, division, print_function
__metaclass__ = type
```

Files that are empty or consist entirely of variable assignments (documentation-only Python files) are also exempt.

Declaring a minimum Python version of 3 or later is preferred over adding the boilerplate.
The boilerplate supports Python 2 only, and `ansible-core` 2.17 and later no longer provide these sanity tests.

## Sanity ignore files

Sanity ignore files must only contain entries that are permitted by the Ansible Lint [sanity rules](https://docs.ansible.com/projects/lint/rules/sanity/).
Invalid entries trigger `sanity[cannot-ignore]` errors and must be removed.

## Pylint checks

Ansible enforces pylint rules that differ from general Python conventions:

- **`disallowed-name`**: Using `_` as a variable name to capture unused return values is a common Python pattern but is not permitted in Ansible plugins and modules. See [this discussion](https://github.com/ansible/ansible/issues/79646) for background.
- **`unused-import`**: Remove unused imports from plugin and module code.

## Python version support

Python 2.7 is no longer supported by Red Hat Ansible Automation Platform and is not required for certified collections.
To declare the minimum Python version for your collection, add a `tests/config.yml` file with a `python_requires` setting.
See the [ansible.utils example](https://github.com/ansible-collections/ansible.utils/blob/main/tests/config.yml) for the expected format.

Keep `tests/config.yml` in the built collection.
Automation Hub applies the setting during import only if the file is included in the collection upload.
Declare a minimum Python version that the `ansible-core` release used for certification supports, currently 3.12 or earlier.
Sanity tests fail to run when no supported Python version matches your specifier.

## Shell script checks

The `shellcheck` sanity test flags issues in shell scripts.
Address these issues where possible, or add them to your sanity ignore files if they cannot be resolved.

## Additional reference

- The [partner-certification-checker](tooling.md#certification-checker) provides a GitHub workflow that runs sanity and static analysis checks in CI/CD pipelines.
