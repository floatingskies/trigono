# Trigono — Plataforma de Trigonometria e Teorema de Pitágoras

> A trigonometry + Pythagoras learning platform with interactive visuals, step-by-step
> resolution ("modo de fazer"), exact values, and a classroom screen-sharing panel.

**Trigono** é um aplicativo web completo, em português (pt-BR), para estudar e resolver
trigonometria e o Teorema de Pitágoras — no nível de uma ferramenta interativa de geometria.
É um único arquivo `index.html` sem dependências além do PeerJS (para o compartilhamento de
tela da sala de aula). Abra no navegador e use.

---

## Funcionalidades

### 1. Conversor Preciso de Ângulos
- Graus → radianos e radianos → graus, com **fração exata de π** (ex.: 22.5° = **π/8**, não apenas `0.3927`).
- Passo a passo da conversão + valores notáveis do ângulo, quando existem.

### 2. Tabela de Ângulos Notáveis
- Todos os ângulos de **0° a 360° em passos de 15°**, cobrindo as **6 funções** (sen, cos, tan, sec, csc, cot).
- Formas **exatas** (√3/2, (√6−√2)/4, 2−√3 …) e aproximadas, com tabela de sinais por quadrante.
- Cartões dos triângulos especiais **30°–60°–90°** e **45°–45°–90°**.

### 3. Visualizador do Círculo Trigonométrico + Ondas
- Círculo unitário interativo com arco θ, seno, cosseno e tangente na reta `x = 1`.
- **Destaque do quadrante**, pontos de 15° em 15°, coordenadas do ponto P e valores exatos.
- Botão **▶ Girar** para animar o ângulo continuamente.
- Plotador senoidal/cossenoidal `f(x) = A·sen(B·x)` com período, amplitude e marcador vinculado ao círculo.

### 4. SOH–CAH–TOA
- As três razões do triângulo retângulo: **sen = CO/h**, **cos = CA/h**, **tan = CO/CA**.
- Construtor interativo: escolha ângulo α e hipotenusa h e veja os lados, o triângulo desenhado e a conferência exata das razões (inclusive formas exatas para ângulos notáveis).

### 5. Teorema de Pitágoras
- Dados dois valores (cateto, cateto, hipotenusa), calcula o terceiro com passo a passo.
- **Verificador de terno pitagórico**: se os três lados forem informados, confirma ou refuta a igualdade a² + b² = c².
- Botões rápidos com ternos clássicos (3·4·5, 5·12·13, 8·15·17, 7·24·25, 1·1·√2, 1·√3·2).
- Desenho em escala + ângulos agudos.

### 6. Triângulo Retângulo Completo
- Dois lados quaisquer → todos os elementos (lados, ângulos, área, perímetro) com SOH–CAH–TOA embutido.

### 7. Análise Completa de Arcos
- **Determinação positiva mínima** (arco de 1ª volta), **determinação negativa mínima**, quantidade de voltas,
  **quadrante**, posição (eixo x/y positivo/negativo), ângulo de referência, sinais, ângulos **côngruos** e valores exatos.
- Miniatura do círculo desenhando o arco reduzido com quadrante destacado.

### 8. As 6 Funções Trigonométricas
- sen, cos, tan, sec, csc e cot com quadrante, sinal, ângulo de referência, forma exata e verificação da
  identidade fundamental sen² + cos² = 1.

### 9. Resolvedor Passo a Passo
- Digite a expressão **como no caderno**: `sen(45) + cos(30)`, `20 * sen(30)`, `(sen(30))^2 + (cos(30))^2`,
  `sqrt(3) * tan(60)`, `arcsen(1/2)`…
- O sistema **para a expressão**, converte graus→radianos e mostra **cada operação substituída por números**.
- Funções: `sen, cos, tan, sec, csc, cot` (graus), `arcsen, arccos, arctan` (devolvem graus),
  `sqrt, abs, ln, log, exp`, constantes `pi` e `e`, operadores `+ − * / ^` e parênteses.

### 10. Lei dos Senos e Cossenos
- Com desenho em escala e passo a passo; quando C = 90°, a lei se reduz automaticamente a Pitágoras.

### 11. Adição e Subtração de Arcos
- sen(A±B), cos(A±B), tan(A+B) com verificação direta pelo cálculo do ângulo resultante.

### 12. Arco Duplo e Arco Metade
- sen(2θ), cos(2θ) nas três formas, tan(2θ), sen(θ/2), cos(θ/2) com **sinal decidido pelo quadrante** e tan(θ/2) sem ambiguidade.

### 13. Transformação em Produto
- sen p ± sen q e cos p ± cos q para produto, com verificação direta.

### 14. Equações Trigonométricas
- **sen(x) = k**, **cos(x) = k** e **tan(x) = k** com valor principal, simetrias, soluções na 1ª volta,
  solução geral em graus e radianos (formas exatas de π quando existem).

### 15. Geometria do Círculo
- Arco L = θ·r, área do setor, corda, segmento circular e perímetro, com setor desenhado.

### Painel do Professor (transmissão de tela)
- Alunos entram compartilhando a tela (WebRTC/PeerJS) ou como **observadores**.
- O professor (credenciais em *Painel do Professor*) vê as telas em tempo real, sem tela preta:
  os vídeos mostram **“AO VIVO”** quando o sinal chega e o cartão de identificação do aluno quando este
  escolheu o modo observador.
- Lista de ações/histórico da turma e botão para limpar a sessão.
- Fallback offline via `localStorage` quando o servidor de registro não está acessível.

---

## Como usar

Basta abrir `index.html` em qualquer navegador moderno (Chrome, Edge, Firefox).

- **Compartilhar tela (recomendado):** digite seu nome e clique em *Entrar e Compartilhar Tela*.
- **Sem compartilhar:** clique em *Continuar sem compartilhar (modo observador)* — o app continua 100% funcional.

> Observação: `getDisplayMedia` exige contexto seguro (HTTPS ou `localhost`) e um gesto do usuário.
> Se você abrir o arquivo direto de `file://` e o compartilhamento falhar, o app cai automaticamente
> no modo observador — nada de tela preta para o professor.

### Credenciais do painel do professor
- Usuário: `administrator`
- Senha: `$uportE99`

*(Altere as credenciais no arquivo antes de usar em produção.)*

---

## Exemplos para o Resolvedor

| Expressão no caderno | Como digitar |
|---|---|
| sen 45° + cos 30° | `sen(45) + cos(30)` |
| 2·sen30°·cos60° | `2 * sen(30) * cos(60)` |
| sen²30° + cos²30° | `(sen(30))^2 + (cos(30))^2` |
| 20·sen 30° | `20 * sen(30)` |
| √3 · tan 60° | `sqrt(3) * tan(60)` |
| arcsen(1/2) | `arcsen(1/2)` |

Funções trigonométricas interpretam o argumento em **graus**; as inversas devolvem **graus**.

---

## Fórmulas verificadas neste aplicativo

- **Pitágoras:** a² + b² = c²
- **SOH–CAH–TOA:** sen = CO/h · cos = CA/h · tan = CO/CA
- **Conversão:** rad = graus × π/180
- **Identidade fundamental:** sen²θ + cos²θ = 1
- **Tangente e recíprocas:** tan = sen/cos · cot = cos/sen · sec = 1/cos · csc = 1/sen
- **Lei dos Senos:** a/sen(A) = b/sen(B) = c/sen(C) = 2R
- **Lei dos Cossenos:** c² = a² + b² − 2ab·cos(C)
- **Adição de arcos:** sen(A±B), cos(A±B), tan(A+B)
- **Arco duplo:** sen(2θ)=2senθcosθ · cos(2θ)=cos²θ−sen²θ=2cos²θ−1=1−2sen²θ · tan(2θ)=2tanθ/(1−tan²θ)
- **Arco metade:** sen(θ/2)=±√((1−cosθ)/2) · cos(θ/2)=±√((1+cosθ)/2) · tan(θ/2)=senθ/(1+cosθ)
- **Produto:** sen p ± sen q e cos p ± cos q
- **Círculo:** L = θ·r (θ em rad) · setor = r²θ/2 · corda = 2r·sen(θ/2) · segmento = (r²/2)(θ − senθ)

---

## Arquitetura

| Item | Detalhe |
|---|---|
| Estrutura | Um único `index.html` (HTML5 + CSS3 + JavaScript puro) |
| Gráficos | Canvas API (círculo, onda, triângulos, setor) com suporte a HiDPI |
| Tema | Claro/escuro com persistência em `localStorage` |
| Sinais | WebRTC via PeerJS (CDN) com fallback `localStorage` + `BroadcastChannel` |
| Testes | Conjunto de testes headless em Node (ver `test_math.js`) cobre fórmulas, formas exatas e o resolvedor |
| Idioma | Português (pt-BR) |

---

## Desenvolvimento

Nenhum build é necessário. Para validar o JavaScript inline:

```bash
# extrair e checar sintaxe
# (o script interno fica entre a última dupla <script>…</script>)
node --check inline.js
```

O conjunto de testes unitários (`/tmp/opencode/test_math.js` durante o desenvolvimento) usa um DOM
simulado para validar `piFraction`, `exactOf`, o resolvedor de expressões e os principais fluxos de cálculo.

### LGPD / Privacidade
- Só são coletados: nome do aluno, sinal da transmissão durante a sessão ativa e histórico de ações.
- O registro remoto é opcional (`jsonblob.com`); sem internet, tudo fica no `localStorage` do navegador.

---

## Licença

MIT — veja [LICENSE](./LICENSE).