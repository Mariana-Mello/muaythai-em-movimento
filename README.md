# Muay Thai em Movimento

Site educativo em português com um boneco articulado em SVG que demonstra
golpes e exercícios em animação. Feito com HTML, CSS e JavaScript puro —
sem dependências, sem build. É só abrir os arquivos no navegador.

## Páginas

- **index.html** / **muaythai-em-movimento.html** — dicionário animado de golpes
  (básico, intermediário e avançado) com termos em tailandês e combinações.
- **aquecimento-condicionamento.html** — aquecimento e condicionamento físico
  (mobilidade, condicionamento metabólico e trabalho específico de luta).
- **treino-funcional.html** — treino funcional organizado por padrão de movimento
  (agachar, dobradiça de quadril, empurrar/puxar e core funcional).
- **regras-e-faltas.html** — regras e pontuação da luta, faltas proibidas e
  etiqueta da academia (mestre, colegas e dia de troca de graduação).

As quatro páginas se linkam entre si pelo topo e pelo rodapé.

## Como ver localmente

Abra o `index.html` no navegador. Para os links entre páginas e os ícones
funcionarem, mantenha os cinco arquivos `.html` e a pasta `assets/` juntos.

Se quiser servir localmente:

```bash
# dentro desta pasta
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Deploy na Vercel

O projeto é estático, então o deploy é direto:

1. Suba esta pasta para um repositório no GitHub.
2. Em vercel.com, importe o repositório.
3. Framework preset: **Other** (nenhum). Build command: vazio.
   Output directory: a raiz (deixe em branco).
4. Deploy. O `index.html` já é o ponto de entrada.

Alternativa sem GitHub: instale a CLI (`npm i -g vercel`) e rode `vercel`
dentro desta pasta.

## Observações

- As animações são ilustrativas e servem para aprender a terminologia e os
  padrões de movimento — não substituem a orientação de um professor (kru).
- As poses em vista lateral (ponte de glúteo, bird dog) são mais estilizadas
  por causa da limitação do desenho 2D.
- Suporte a `prefers-reduced-motion`: quem tiver essa preferência ativada no
  sistema vê a pose de impacto de cada movimento em vez da animação.

## 🤝 Contribuindo

Contribuições são bem-vindas! Veja o [CONTRIBUTING.md](CONTRIBUTING.md) para
saber como propor mudanças.

## 📄 Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo
[LICENSE](LICENSE) para mais informações.
