Secure Publishing Best Practices
================================

This guide collects recommendations for publishing Python packages
securely with Twine 6.x. It expands on the
:ref:`Configuration <entering-credentials>`, *Keyring Support*, and
*Environment Variables* sections of the main documentation, focusing
on credentials, integrity, and release hygiene.

.. note::

   The examples below assume you build your distributions first
   (for example with ``python -m build``) and that you have a recent
   Twine installed (``pip install --upgrade twine``).

PyPI API Tokens
---------------

Prefer `API tokens`_ over account passwords for every upload. Tokens
can be scoped and revoked independently of your account password, so
a leaked token has a limited blast radius.

* Create a **project-scoped** token wherever possible, rather than an
  account-wide token. A project-scoped token can only upload to a
  single project.
* Treat tokens as secrets: never commit them to version control, and
  rotate or revoke them if you suspect exposure.
* On PyPI and Test PyPI the username is **always** the literal string
  ``__token__``; the token itself (which starts with ``pypi-``) is the
  password.

Configure tokens in ``.pypirc``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Twine reads repository configuration from a ``.pypirc`` file in your
home directory (or the path given with ``--config-file``). For the
full file format, see the `.pypirc specification`_.

.. code-block:: ini

   [distutils]
   index-servers =
       pypi
       testpypi

   [pypi]
   username = __token__
   password = pypi-AgEIcHlwaS5vcmcCJ...  # your PyPI token

   [testpypi]
   username = __token__
   password = pypi-AgENdGVzdC5weXBpL...  # your Test PyPI token

.. warning::

   ``.pypirc`` stores credentials in plaintext. Restrict its
   permissions so other users cannot read it:

   .. code-block:: bash

      chmod 600 ~/.pypirc

.. note::

   Supplying any username other than ``__token__`` when uploading to
   PyPI or Test PyPI will fail. Either set ``username = __token__`` or
   omit the username entirely and let Twine default it.

Store tokens with keyring
^^^^^^^^^^^^^^^^^^^^^^^^^^

To avoid writing the token to disk in plaintext, store it in your
system keyring instead (see the *Keyring Support* section of the main
documentation for setup and headless usage):

.. code-block:: bash

   keyring set https://upload.pypi.org/legacy/ __token__

Paste the token when prompted. For Test PyPI, use
``https://test.pypi.org/legacy/``. With the token in keyring you can
drop the ``password`` line from ``.pypirc`` entirely; Twine will look
it up automatically.

In non-interactive environments (such as CI), pass
``--non-interactive`` (or set ``TWINE_NON_INTERACTIVE=1``) so Twine
fails fast instead of blocking on a prompt when credentials are
missing.

.. tip::

   In CI you can avoid long-lived tokens altogether by using Trusted
   Publishing. See `Attestations and Trusted Publishing`_ below.

Pre-upload Security Checks
--------------------------

Always inspect and validate your artifacts before uploading.

Run ``twine check`` on every distribution to confirm its long
description will render on PyPI:

.. code-block:: bash

   twine check dist/*

Add ``--strict`` to turn warnings into a non-zero exit status, which
is recommended in CI so that, for example, a missing
``long_description_content_type`` fails the build:

.. code-block:: bash

   twine check --strict dist/*

.. note::

   ``twine check`` currently validates **only** the package's long
   description (its rendering on PyPI). It is not a full metadata or
   security linter, so treat a passing ``check`` as necessary but not
   sufficient.

Metadata validation
^^^^^^^^^^^^^^^^^^^

Build with a standards-based tool so that metadata is generated
correctly, then check the result and inspect the contents before
uploading:

.. code-block:: bash

   python -m build
   twine check --strict dist/*
   tar tzf dist/pkg-1.0.0.tar.gz   # inspect the sdist contents
   python -m zipfile -l dist/pkg-1.0.0-py3-none-any.whl

Verify the files are the ones you intend to publish (for example by
recording their SHA-256 digests) before running ``twine upload``.

GPG Signing (legacy)
--------------------

Twine 6.x still accepts GPG signatures. You can let Twine invoke
``gpg`` for you with ``--sign`` (optionally selecting a program with
``--sign-with`` and a key with ``--identity``):

.. code-block:: bash

   twine upload --sign --identity <KEYID> dist/*

``--identity`` must be given together with ``--sign``. Alternatively,
sign the files yourself and pass the detached ``.asc`` signatures
alongside their distributions, so you type your passphrase directly
into ``gpg``:

.. code-block:: bash

   gpg --detach-sign -a dist/pkg-1.0.0.tar.gz
   twine upload dist/pkg-1.0.0.tar.gz dist/pkg-1.0.0.tar.gz.asc

.. warning::

   **PyPI and Test PyPI silently ignore GPG signatures** (since May
   2023). Uploading a signature to PyPI has no effect, and Twine will
   print a warning. A future version of Twine may remove PGP support
   entirely; see `Twine issue #1009`_. Do **not** rely on GPG
   signatures for the integrity of packages published to PyPI.

.. note::

   For verifiable provenance on PyPI, use digital attestations with
   Trusted Publishing instead; see the next section.

Attestations and Trusted Publishing
-----------------------------------

The recommended way to publish securely to PyPI is `Trusted
Publishing`_ combined with digital attestations.

* **Trusted Publishing** uses short-lived OpenID Connect (OIDC)
  credentials issued by your CI provider, so you never store a
  long-lived API token. When an upload runs longer than the token's
  validity window, Twine 6.2+ automatically refreshes the token
  mid-upload.
* **Attestations** (`PEP 740`_) provide cryptographically verifiable
  provenance for your artifacts. Upload them with the experimental
  ``--attestations`` flag:

  .. code-block:: bash

     twine upload --attestations dist/*

.. note::

   ``--attestations`` is experimental and is only supported on PyPI
   and Test PyPI. On other indexes Twine will warn that attestations
   are not supported.

Release Versioning and ``--skip-existing``
------------------------------------------

Version numbering
^^^^^^^^^^^^^^^^^

Follow `PEP 440`_ (and the `Python Packaging versioning
guidance`_). Use explicit pre-release suffixes so that ``pip``
treats them as pre-releases:

* Alpha: ``1.0.0a1``
* Beta: ``1.0.0b1``
* Release candidate: ``1.0.0rc1``
* Development build: ``1.0.0.dev1``
* Final release: ``1.0.0``

By default, ``pip install your_package`` installs only final
releases; users opt in to pre-releases with
``pip install --pre your_package``.

Pre-release vs. final
^^^^^^^^^^^^^^^^^^^^^

Upload to `Test PyPI`_ first and verify the result before publishing
to PyPI:

.. code-block:: bash

   twine upload -r testpypi dist/*
   # verify the project page and a test install, then:
   twine upload dist/*

Idempotent re-runs with ``--skip-existing``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When a release uploads several files and one fails partway through,
re-running with ``--skip-existing`` continues past files that already
exist instead of erroring:

.. code-block:: bash

   twine upload --skip-existing dist/*

.. note::

   As of Twine 6.2, ``--skip-existing`` is only supported for PyPI
   and Test PyPI. Support for working around the behavior of other
   indexes has been removed.

.. warning::

   Files on PyPI are immutable: you cannot re-upload a file under a
   version that already exists, even with ``--skip-existing``. If you
   need to ship a change, bump the version number and publish a new
   release.


.. _`API tokens`: https://pypi.org/help/#apitoken
.. _`.pypirc specification`:
   https://packaging.python.org/specifications/pypirc/
.. _`Trusted Publishing`: https://docs.pypi.org/trusted-publishers/
.. _`PEP 740`: https://peps.python.org/pep-0740/
.. _`PEP 440`: https://peps.python.org/pep-0440/
.. _`Python Packaging versioning guidance`:
   https://packaging.python.org/en/latest/discussions/versioning/
.. _`Test PyPI`: https://packaging.python.org/guides/using-testpypi/
.. _`Twine issue #1009`: https://github.com/pypa/twine/issues/1009
