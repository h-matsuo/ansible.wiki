### 開発環境のセットアップ

```sh
# 初回
$ python3 -m venv venv
$ . venv/bin/activate
$ pip install -r requirements.txt
$ . hacking/env-setup

# 次回以降
$ . venv/bin/activate && . hacking/env-setup
```

参考：[Ansible module development: getting started](https://docs.ansible.com/ansible/latest/dev_guide/developing_modules_general.html)


### 開発プロセス

[Ansibullbot への適切な指示](https://docs.ansible.com/ansible/latest/community/development_process.html#ansibullbot) が必要

[Ansible Community Guide](https://docs.ansible.com/ansible/latest/community/) も参照


### モジュールのフォーマット

[Module format and documentation](https://docs.ansible.com/ansible/latest/dev_guide/developing_modules_documenting.html#developing-modules-documenting) を参照

書いたドキュメントは以下のコマンドでビルド可能：

```sh
pip install -U Sphinx
cd docs/docsite/
MODULES=rabbitmq_vhost_limits make webdocs
open _build/html/modules/rabbitmq_vhost_limits_module.html
```

### モジュールのテスト

```sh
$ test/runner/ansible-test integration --docker ubuntu1604 -v rabbitmq_vhost_limits
```

参考：[Integration tests](https://docs.ansible.com/ansible/latest/dev_guide/testing_integration.html)