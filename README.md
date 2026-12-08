# Grade do Coordenador — Planejamento Acadêmico UNIPAR

Site estático do portal de consulta da grade por coordenador, publicado em
**GitHub Pages**: <https://planejamento-unipar.github.io/grade-coordenador/2027/>

## Nada aqui é escrito à mão

Todo o conteúdo é **gerado** a partir das Folhas Docente que ficam no `Z:` da rede
interna, por `gerar_dados.py` e `publicar_pages.ps1` (que moram fora deste
repositório, na pasta do Planejamento Acadêmico). Editar um arquivo daqui não
muda nada: a próxima publicação sobrescreve.

| Caminho | O que é |
|---|---|
| `2027/index.html` | A página. Carrega a **grade cifrada** dentro de si (gzip + AES-GCM). |
| `2027/quadro.json` | As fichas de acesso e o quadro docente, cifrados por unidade. |
| `2027/listas.json` | As listas de frequência, cifradas por unidade. |
| `2027/comp26.json` | O comparativo 2026 × 2027, cifrado. |
| `2027/lyceum.json` | Matrícula funcional → código do Lyceum. Só pares de números. |
| `index.html` (raiz) | Redireciona para o ano corrente. |
| `robots.txt`, `.nojekyll` | Pedem aos buscadores que não indexem; desligam o Jekyll. |

## O repositório é público, e por isso tudo vai cifrado

O GitHub Pages de uma organização no plano gratuito **só serve repositório
público**: qualquer pessoa com o link baixa estes arquivos. Por isso nada de
legível vai neles.

- **Sem a senha de alguém, o que se baixa não diz nada**: nem nome de professor,
  nem de curso, nem matrícula. Cada acesso aparece como um identificador opaco
  (o SHA-256 do login) e um salt.
- A chave de cada pessoa é derivada da **senha dela** (PBKDF2-SHA256, 600.000
  iterações) e abre uma ficha AES-GCM; dentro da ficha vêm as chaves da grade e
  das unidades a que ela responde.
- **Salário, valor hora-aula, CPF, e-mail, admissão e vínculo não são publicados
  em forma nenhuma** — nem cifrados.
- Tirar o acesso de alguém é tirar a linha dela da planilha de acesso: na
  publicação seguinte a ficha deixa de existir no arquivo que vai para o ar.

> ⚠️ **O histórico é a parte que não se desfaz.** Apagar um arquivo num commit
> novo não apaga o commit antigo — quem clona leva tudo. Foi por isso que este
> repositório foi **recriado do zero em 08/12/2026**, sem histórico: o anterior
> guardava builds em que a grade ia em claro. Se algum dia um arquivo legível
> entrar aqui por engano, o conserto é recriar o repositório outra vez, não
> apagar o arquivo.

Documentação completa (para pessoas e para o Claude Code) fica junto dos
scripts, na pasta do Planejamento Acadêmico: `DOCUMENTACAO_Portal.md` e
`CLAUDE.md`.
