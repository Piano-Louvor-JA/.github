# Contribuindo com o Piano LouvorJA

Obrigado pelo interesse em contribuir! O Piano LouvorJA é um ecossistema adventista para planejar cultos, trabalhar com hinos e conteúdo bíblico, e projetar em desktop, web, celular e TV.

## Antes de começar

1. **Leia a documentação canônica**: <https://piano-louvor-ja.github.io/wiki/>
2. **Procure uma issue existente** antes de abrir uma nova. Se for uma ideia nova, abra uma issue e alinhe o escopo antes de escrever código.
3. **Concordar em SPEC e critérios de aceite antes de alterar contratos** (APIs, formatos de dados, schemas). Mudanças de contrato passam por issue/PR de discussão primeiro.

## Fluxo de contribuição

- **Branch própria a partir de `staging`** (nos repositórios de produto) — nunca abra PR direto para `main`, e nunca faça push direto em branches protegidas.
- **Pull request pequeno e focado**: um assunto por PR. PRs gigantes são devolvidos para divisão.
- **Base por repositório**: siga o `CONTRIBUTING.md` e a proteção de branch do repositório específico quando existirem.

## Qualidade exigida

- **Commits assinados** (`git commit -S`, assinatura GPG/SSH verificável). Commits não assinados são rejeitados.
- **Conventional Commits** (`feat:`, `fix:`, `docs:`, `ci:`, …).
- **TDD onde aplicável**: testes falham antes do código (RED → GREEN → REFACTOR). PRs de comportamento novo sem teste são devolvidos.
- **CI verde obrigatório**: nenhum PR é mergeado com checks vermelhos ou pendentes — incluindo checks de terceiros.
- **Revisão humana independente antes do merge**: no mínimo 1 approval de um mantenedor com acesso de escrita.
- **Paridade de plataforma**: features existentes em desktop/web/apk/TV devem manter comportamento equivalente entre plataformas, exceto limitação documentada.

## O que não aceitamos

- Dados pessoais, segredos ou credenciais em código, issues ou comentários.
- Conteúdo de terceiros sem licença/autorização (hinos e letras têm detentores de direitos — incluindo o SDA Hymnal).
- Bypass de gates de qualidade (merge forçado, desativar testes para "ficar verde").

## Reporte de problemas de segurança

**Não use issues públicas para vulnerabilidades.** Siga [SECURITY.md](SECURITY.md).

## Licença

Ao contribuir, você concorda que sua contribuição será licenciada sob a mesma licença MIT do repositório receptor.
