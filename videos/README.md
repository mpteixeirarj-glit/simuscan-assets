# Vídeos de exame do SimuScan

Vídeos de cortes axiais tocados pelo console Gama do SimuScan (Retro Recon e a página de aquisição de
imagens do exame). Eles são servidos pelo GitHub Pages deste repositório:

```
https://mpteixeirarj-glit.github.io/simuscan-assets/videos/<arquivo>.mp4
```

Enquanto o arquivo de um exame não existir aqui, o SimuScan mostra o aviso **"Vídeo em produção"**.
No app, o catálogo fica em `src/data/gama/videos.js` (repositório `simuscan-app`).

## Vídeos atuais (nomes padrão)

Os nomes abaixo são o **padrão**: não renomeie, porque o app procura exatamente estes arquivos.

| Arquivo | Conteúdo | Sentido dos cortes |
|---|---|---|
| `cranio-sem-contraste.mp4` | Crânio sem contraste, janela de cérebro | sobe (pescoço → vértice) |
| `angio-cranio-arterial.mp4` | Angio de crânio, fase arterial | sobe |
| `angio-cranio-venosa.mp4` | Angio de crânio, fase venosa | sobe |
| `spn.mp4` | Seios da face e crânio, janela óssea | sobe |
| `coronaria.mp4` | Angio de coronárias | desce |
| `mediastino-tx.mp4` | Tórax, janela de mediastino | desce |
| `pulmao-tx.mp4` | Tórax, janela de pulmão | desce |
| `mediastino-tx.abd.plv.mp4` | Tórax, abdome e pelve, partes moles | desce |
| `pulmao-tx.abd.plv.mp4` | Tórax, abdome e pelve, janela de pulmão | desce |
| `abdplv-sem-contraste.mp4` | Abdome e pelve sem contraste | desce |
| `abdplv-nefrografica.portal.mp4` | Abdome e pelve, fase portal (nefrográfica) | desce |
| `abdplv-tardia.mp4` | Abdome e pelve, fase tardia (excretora) | desce |
| `entero.mp4` | Enterografia | desce |

## Dados brutos (vídeo da aquisição)

Na aquisição do exame, o raio X toca primeiro um vídeo curto de **dados brutos** (poucos cortes); o tempo de
exposição é a duração dele. Depois de 3 s rodam as reconstruções (os vídeos da tabela acima), uma por vez,
com 1,5 s entre elas. Um arquivo por tipo de exame:

| Arquivo | Protocolos |
|---|---|
| `rawdata.cranio.mp4` | 1.1 Crânio rotina |
| `rawdata.angio-cranio.mp4` | 1.8 Crânio angio |
| `rawdata.spn.mp4` | 1.2 Seios da face, 1.7 Face |
| `rawdata.torax.mp4` | 2.2 Tórax rotina |
| `rawdata.coronaria.mp4` | 2.10 Angio de coronárias |
| `rawdata.tx-abd-plv.mp4` | 3.5 Tórax, abdome e pelve |
| `rawdata.abdplv.mp4` | 3.1 Abdome e pelve, 3.6 Abdome, 3.9 Urografia |
| `rawdata.entero.mp4` | 3.10 Enterografia |

Sem o arquivo, a tela mostra "Vídeo em produção" no raio X e usa um tempo estimado pelo comprimento do exame.

## Próximos vídeos (nomes sugeridos)

Prioridade 1: `coluna-cervical.mp4`, `coluna-dorsal.mp4`, `coluna-lombar.mp4`, `pescoco-contraste.mp4`,
`angio-tep.mp4`, `angio-aorta-total.mp4`, `bacia-quadril.mp4`, `joelho.mp4`, `tornozelo-pe.mp4`,
`ombro.mp4`, `punho-mao.mp4`.

Prioridade 2: `mmii.mp4`, `cotovelo.mp4`, `score-calcio.mp4`, `colonografia.mp4`, `ouvido-mastoide.mp4`,
`hipofise.mp4`.

Prioridade 3: `perfusao-cranio.mp4`, `biopsia.mp4`.

Opcionais: `coxa.mp4`, `perna.mp4`, `braco.mp4`, `antebraco.mp4`, `orbitas.mp4`.

Os protocolos que cada vídeo cobre estão no `ORIENTACOES-SIMUSCAN.md` do `simuscan-app` (seção 6).
Um vídeo novo só passa a tocar depois de entrar no catálogo do app.

## Regras para cada vídeo

- **Formato:** MP4 com vídeo **H.264** (o que todos os navegadores tocam), de preferência **512×512**, sem áudio.
- **Tamanho máximo:** **25 MB** por arquivo.
- **Sentido:** de preferência com os cortes **descendo** (cabeça → pés).
- **Nome:** minúsculas, sem acento e sem espaço; palavras separadas por hífen.
- **Sem identificação:** nada de nome, ID ou data de nascimento do paciente, nome ou logotipo da
  instituição, nem nome, logotipo ou tela de **fabricante** de equipamento. Corte ou cubra essas
  informações antes de enviar.
- Material de uso **educacional**.

## Como enviar

1. Abra a pasta `videos/` no GitHub e use **Add file → Upload files**.
2. Confira se o nome do arquivo segue as regras acima.
3. Faça o commit na branch `main`. Em alguns minutos o GitHub Pages publica o arquivo.
