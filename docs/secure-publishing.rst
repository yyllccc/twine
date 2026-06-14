安全发布最佳实践
================

本文档介绍使用 Twine 发布 Python 包时的安全最佳实践，涵盖凭据管理、
包安全检查、签名以及版本发布规范。

.. note::

   本文档中的所有配置示例均基于 Twine 6.x 语法。请确保你使用的是
   最新版本的 Twine：

   .. code-block:: bash

      pip install --upgrade twine


PyPI API Token 的配置与权限管理
-------------------------------

自 2024 年起，PyPI 已强制要求使用 API Token 进行上传认证，不再接受
账户密码。正确配置和管理 API Token 是安全发布的第一步。

创建 API Token
^^^^^^^^^^^^^^

1. 登录 `PyPI`_ 并进入 **Account Settings → API tokens**。
2. 点击 **Add API token**。
3. 选择 Token 的作用范围（Scope）：

   - **Entire account** — 可上传账户下的所有项目（不推荐用于日常发布）。
   - **Scoped to project** — 仅限上传到指定项目（推荐，遵循最小权限原则）。

4. 生成后立即复制 Token 值，页面关闭后将无法再次查看。

.. warning::

   切勿将 API Token 硬编码到脚本、配置文件或版本控制系统中。
   泄露的 Token 可能导致恶意包被上传到你的项目名下。

使用 .pypirc 配置 Token
^^^^^^^^^^^^^^^^^^^^^^^^

:file:`.pypirc` 文件位于用户主目录（``~/.pypirc``），是 Twine 默认的
凭据配置文件。使用 API Token 时，用户名固定为 ``__token__``，密码为
Token 值：

.. code-block:: ini

   [pypi]
   username = __token__
   password = pypi-AgEIcHlwaS5vcmcCJG...（完整的 API Token）

   [testpypi]
   username = __token__
   password = pypi-AgEIcHlwaS5vcmcCJG...（TestPyPI 的 API Token）

也可以为私有仓库配置独立的 section：

.. code-block:: ini

   [distutils]
   index-servers =
       pypi
       testpypi
       private-repo

   [pypi]
   username = __token__
   password = pypi-AgEIcHlwaS5vcmcCJG...

   [testpypi]
   username = __token__
   password = pypi-AgEIcHlwaS5vcmcCJG...

   [private-repo]
   repository = https://private.repo.example.com/legacy/
   username = __token__
   password = your-private-token

使用 ``--config-file`` 可以指定非默认路径的配置文件：

.. code-block:: bash

   twine upload --config-file /path/to/custom/.pypirc dist/*

.. warning::

   请确保 :file:`.pypirc` 文件的权限设置为仅所有者可读写：

   .. code-block:: bash

      chmod 600 ~/.pypirc

使用 Keyring 安全存储凭据
^^^^^^^^^^^^^^^^^^^^^^^^^

`keyring`_ 已随 Twine 一同安装，它利用操作系统的安全存储后端（如
macOS Keychain、Windows Credential Manager、Linux Secret Service）
来保存凭据，避免将 Token 以明文写入 :file:`.pypirc`。

**设置 PyPI Token：**

.. code-block:: bash

   keyring set https://upload.pypi.org/legacy/ __token__

然后在提示符后粘贴你的 API Token。

**设置 TestPyPI Token：**

.. code-block:: bash

   keyring set https://test.pypi.org/legacy/ __token__

设置完成后，Twine 会在上传时自动从 Keyring 中检索凭据，无需手动输入，
也无需在 :file:`.pypirc` 中存储密码。

**验证 Keyring 是否正常工作：**

.. code-block:: bash

   keyring get https://upload.pypi.org/legacy/ __token__

.. note::

   在无图形界面的 Linux 服务器环境中使用 Keyring，需要额外配置后端。
   参见 `Using Keyring on headless systems`_。

   如果 Keyring 引起不必要的提示或错误，可以通过以下命令禁用：

   .. code-block:: bash

      keyring --disable

CI/CD 环境中的凭据管理
^^^^^^^^^^^^^^^^^^^^^^

在持续集成环境中，推荐使用以下两种方式之一：

**方式一：环境变量（适用于简单场景）**

.. code-block:: bash

   export TWINE_USERNAME=__token__
   export TWINE_PASSWORD=pypi-AgEIcHlwaS5vcmcCJG...
   twine upload dist/*

大多数 CI 平台（GitHub Actions、GitLab CI 等）提供密钥管理功能，
应将 Token 存储为 CI 平台的 Secret，而非明文写入工作流配置。

**方式二：Trusted Publishing（推荐，适用于 GitHub Actions 等）**

Trusted Publishing 基于 OpenID Connect (OIDC) 协议，无需管理长期有效的
API Token。Twine 会自动检测 CI 环境中的 OIDC 凭据并完成 Token 交换。

以 GitHub Actions 为例，在工作流中配置：

.. code-block:: yaml

   # .github/workflows/release.yml
   jobs:
     publish:
       runs-on: ubuntu-latest
       permissions:
         id-token: write  # 必须：用于 OIDC Token 交换
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-python@v5
           with:
             python-version: "3.x"
         - run: pip install build twine
         - run: python -m build
         - run: twine upload dist/*

同时需要在 PyPI 项目的 **Publishing** 设置中配置 Trusted Publisher，
填写 GitHub 仓库名和工作流文件名。

.. note::

   使用 Trusted Publishing 时，无需设置 ``TWINE_USERNAME``、
   ``TWINE_PASSWORD`` 或 :file:`.pypirc` 文件。Twine 会自动检测
   环境并处理认证。


发布前的包安全扫描
------------------

在将包上传到 PyPI 之前，应当对分发包进行安全检查，确保元数据正确、
描述可渲染，并排除潜在的安全隐患。

使用 twine check 验证分发包
^^^^^^^^^^^^^^^^^^^^^^^^^^^

``twine check`` 会验证分发包的 ``long_description`` 能否在 PyPI 上
正确渲染，并检查元数据的完整性：

.. code-block:: bash

   twine check dist/*

输出示例：

.. code-block:: text

   Checking dist/mypackage-1.0.0-py3-none-any.whl: PASSED
   Checking dist/mypackage-1.0.0.tar.gz: PASSED

对于更严格的检查，使用 ``--strict`` 将警告视为错误：

.. code-block:: bash

   twine check --strict dist/*

.. note::

   ``--strict`` 会在发现任何警告时返回非零退出码，适合在 CI 流水线中
   使用，以防止有问题的包被意外发布。

常见检查失败及修复方法
^^^^^^^^^^^^^^^^^^^^^^

- **``long_description`` 渲染失败** — 通常是 RST 语法错误。检查
  ``README.rst`` 中的格式问题，确保所有指令和链接正确。

- **``long_description_content_type`` 缺失** — 在 ``pyproject.toml``
  或 ``setup.cfg`` 中显式声明内容类型：

  .. code-block:: toml

     [project]
     readme = "README.md"

     # 或对于 RST 格式：
     # readme = {file = "README.rst", content-type = "text/x-rst"}

- **元数据字段无效** — Twine 使用 ``packaging`` 库严格校验元数据。
  如果出现 ``Invalid distribution metadata`` 错误，检查
  ``pyproject.toml`` 中的字段是否符合 `Core Metadata`_ 规范。

构建后的人工审查
^^^^^^^^^^^^^^^^

除了自动化检查外，建议在发布前进行以下人工审查：

1. **检查分发包内容** — 确认 wheel 和 sdist 中不包含敏感文件
   （如 :file:`.env`、私钥、测试凭据）：

   .. code-block:: bash

      # 查看 sdist 包含的文件列表
      tar tzf dist/mypackage-1.0.0.tar.gz

      # 查看 wheel 包含的文件列表
      unzip -l dist/mypackage-1.0.0-py3-none-any.whl

2. **验证 ``MANIFEST.in`` 或构建配置** — 确保排除了不需要发布的文件。

3. **检查版本号** — 确认版本号符合预期（参见下文
   `预发布版本与正式版本的发布规范`_）。


签名发布包的配置
----------------

GPG 签名可以为分发包提供密码学身份证明。但需要注意，PyPI 的签名
支持正在发生变化。

.. warning::

   自 2023 年 5 月起，PyPI 和 TestPyPI 已**静默忽略**上传时附带的
   PGP 签名。未来版本的 Twine 可能会完全移除 PGP 签名支持。
   详情参见 `twine issue #1009`_。

   如果你使用的是 PyPI，建议转而使用 `Attestations（包来源证明）`_。

GPG 签名流程（适用于私有仓库）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

如果你的私有仓库仍然支持 PGP 签名，可以按以下流程配置。

**前提条件：安装并配置 GPG**

.. code-block:: bash

   # 检查 GPG 是否已安装
   gpg --version

   # 查看已有的密钥
   gpg --list-keys

   # 如果没有密钥，生成一个新的密钥对
   gpg --gen-key

**方式一：让 Twine 自动签名**

使用 ``--sign`` 和 ``--identity`` 选项，Twine 会在上传时自动调用
GPG 对每个分发包进行签名：

.. code-block:: bash

   twine upload --sign --identity "your@email.com" dist/*

``--identity`` 的值可以是 GPG 密钥 ID、邮箱或密钥指纹。Twine 需要
与 ``--sign`` 一起使用 ``--identity``，否则会报
``InvalidSigningConfiguration`` 错误。

如果需要指定非默认的 GPG 程序，使用 ``--sign-with``：

.. code-block:: bash

   twine upload --sign --sign-with gpg2 --identity "your@email.com" dist/*

**方式二：预签名后上传**

先用 GPG 手动签名，再将签名文件与分发包一起上传。这种方式更安全，
因为你直接控制 GPG 的调用过程：

.. code-block:: bash

   # 为每个分发包生成签名
   gpg --detach-sign -a dist/mypackage-1.0.0.tar.gz
   gpg --detach-sign -a dist/mypackage-1.0.0-py3-none-any.whl

   # 上传时同时传入分发包和 .asc 签名文件
   twine upload dist/mypackage-1.0.0.tar.gz dist/mypackage-1.0.0.tar.gz.asc \
                dist/mypackage-1.0.0-py3-none-any.whl dist/mypackage-1.0.0-py3-none-any.whl.asc

.. note::

   Twine 也支持 ``--sign-with`` 使用其他签名程序（如 ``sq``、
   ``minisign`` 等），只要它们接受与 GPG 相同的
   ``--detach-sign -a <filename>`` 调用接口。

Attestations（包来源证明）
^^^^^^^^^^^^^^^^^^^^^^^^^^

Attestations 是 PEP 740 定义的包来源证明机制，是 PGP 签名的现代替代
方案。它通过 Sigstore 等技术，以密码学方式证明包的发布来源（如哪个
GitHub 仓库、哪个工作流触发了发布）。

在支持的 CI 环境中使用 Attestations：

.. code-block:: bash

   twine upload --attestations dist/*

.. warning::

   目前仅 PyPI 和 TestPyPI 支持 Attestations。如果在其他仓库上使用
   ``--attestations`` 选项，Twine 会显示警告信息。

   同时，使用 ``--attestations`` 时必须确保每个分发包都有对应的
   ``.attestation`` 文件，否则会报错。


预发布版本与正式版本的发布规范
------------------------------

合理的版本管理是安全发布的重要环节。错误的版本号可能导致用户意外安装
不稳定的版本，或使自动化发布流程出现混乱。

版本号命名规范
^^^^^^^^^^^^^^

Python 项目应遵循 `PEP 440`_ 版本号规范：

.. code-block:: text

   [N!]N(.N)*[{a|b|rc}N][.postN][.devN]

常见的版本号模式：

+--------------------+--------------------------------+
| 版本号             | 说明                           |
+====================+================================+
| ``1.0.0``          | 正式版本                       |
+--------------------+--------------------------------+
| ``1.0.0a1``        | Alpha 预发布版本               |
+--------------------+--------------------------------+
| ``1.0.0b1``        | Beta 预发布版本                |
+--------------------+--------------------------------+
| ``1.0.0rc1``       | Release Candidate 候选版本     |
+--------------------+--------------------------------+
| ``1.0.0.post1``    | 发布后修复版本                 |
+--------------------+--------------------------------+
| ``1.0.1.dev1``     | 开发版本（不应发布到 PyPI）    |
+--------------------+--------------------------------+

.. note::

   PyPI 会自动识别预发布版本（包含 ``a``、``b``、``rc`` 后缀），
   ``pip install`` 默认**不会**安装预发布版本，除非用户使用
   ``--pre`` 选项或显式指定版本号。

推荐的发布工作流
^^^^^^^^^^^^^^^^

**第一步：先发布到 TestPyPI**

在正式发布前，先将包上传到 `Test PyPI`_ 进行验证：

.. code-block:: bash

   # 构建分发包
   python -m build

   # 检查分发包
   twine check --strict dist/*

   # 上传到 TestPyPI
   twine upload -r testpypi dist/*

然后从 TestPyPI 安装并测试：

.. code-block:: bash

   pip install --index-url https://test.pypi.org/simple/ mypackage

**第二步：正式发布到 PyPI**

确认 TestPyPI 上一切正常后，上传到 PyPI：

.. code-block:: bash

   twine upload dist/*

使用 --skip-existing 处理重复上传
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在 CI/CD 流水线中，可能因为重试或并发构建导致重复上传。使用
``--skip-existing`` 可以让 Twine 在遇到已存在的文件时跳过而不报错：

.. code-block:: bash

   twine upload --skip-existing dist/*

.. warning::

   ``--skip-existing`` **仅支持 PyPI 和 TestPyPI**。如果在其他仓库上
   使用此选项，Twine 会抛出 ``UnsupportedConfiguration`` 错误。

   这意味着你不能对私有仓库使用 ``--skip-existing``。如果你的 CI 流程
   需要对私有仓库实现类似行为，应在调用 ``twine upload`` 前先检查目标
   仓库中是否已存在对应版本。

**典型 CI 场景示例（GitHub Actions）：**

.. code-block:: yaml

   - name: Publish to PyPI
     env:
       TWINE_USERNAME: __token__
       TWINE_PASSWORD: ${{ secrets.PYPI_API_TOKEN }}
     run: |
       twine check --strict dist/*
       twine upload --skip-existing dist/*

版本号与 --skip-existing 的配合策略
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

- **预发布阶段**：使用递增的预发布版本号（如 ``1.0.0a1``、``1.0.0a2``），
  每次都是新版本，通常不需要 ``--skip-existing``。

- **正式发布阶段**：配合 ``--skip-existing`` 使用，以防止 CI 重试时
  意外失败。但需注意，如果版本号相同但内容不同（例如重新构建了 sdist），
  ``--skip-existing`` 会跳过上传，导致旧版本继续生效。

- **发布后修复**：如果发布后发现问题需要修复，应递增补丁版本号
  （如 ``1.0.0`` → ``1.0.1``），而非使用 ``.post1`` 后缀，
  除非修复仅涉及文档或元数据。

.. note::

   已上传到 PyPI 的分发包**无法删除或替换**。如果版本号对应的文件已存在，
   即使使用 ``--skip-existing`` 也无法更新。请确保在发布前充分测试。


.. _`PyPI`: https://pypi.org
.. _`Test PyPI`: https://packaging.python.org/guides/using-testpypi/
.. _`keyring`: https://pypi.org/project/keyring/
.. _`Using Keyring on headless systems`:
   https://keyring.readthedocs.io/en/latest/#using-keyring-on-headless-linux-systems
.. _`PEP 440`: https://peps.python.org/pep-0440/
.. _`Core Metadata`:
   https://packaging.python.org/en/latest/specifications/core-metadata/
.. _`twine issue #1009`: https://github.com/pypa/twine/issues/1009
