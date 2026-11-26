# Preferências globais

## Git: commits
- **Não execute `git add`, `git commit` nem `git push`.** Quem commita é o usuário.
- Ao concluir uma feature, correção ou documentação, **proponha os comandos prontos** em um bloco de código, com `git add` dos arquivos alterados (caminhos explícitos, evite `git add .`) e `git commit -m "..."`.
- Padrão da mensagem: `tipo: descrição curta no imperativo`, em português, sem ponto final.
  - `feat:` nova funcionalidade
  - `fix:` correção de bug
  - `docs:` documentação
- Se a mudança misturar tipos, proponha commits separados, um por tipo.

Exemplo:
```bash
git add src/cpf.py tests/test_cpf.py
git commit -m "feat: adiciona validação de CPF"
```
