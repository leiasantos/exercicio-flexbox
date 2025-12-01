<h1>📦 Flexbox</h1>
<h2>O que é Flexbox?</h2>
<p>Flexbox (Flexible Box Layout) é um módulo do CSS que facilita a distribuição de elementos na página, permitindo alinhamento horizontal, vertical e espaçamento dinâmico — tudo de forma flexível e responsiva.</p>
 
 Problemas que o Flexbox Resolve
✔ Centralização vertical (antes quase impossível 😅)

✔ Espaçamento automático entre itens

✔ Controle total da direção dos elementos

✔ Reordenação dos itens sem alterar o HTML

<header>
      <div aria-hidden="true" style="width:44px;height:44px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#4d8cff)"></div>
      <div>
        <h1>Guia Flexbox — Propriedades</h1>
        <p>Propriedades do <strong>Container</strong> e dos <strong>Itens</strong> (filhos)</p>
      </div>
    </header>
    <table aria-describedby="descricao">
      <caption  style="caption-side:top; text-align:left; padding-bottom:8px; color:var(--muted); font-size:0.95rem;">
        Tabela com as propriedades principais do Flexbox
      </caption>
      <thead>
        <tr>
          <th>Propriedade</th>
          <th>Função / Descrição</th>
        </tr>
      </thead>
      <tbody>
        <!-- Section: Container -->
        <tr >
          <th colspan="2">🎯 1. Propriedades do Container (<code>display: flex</code>)</th>
        </tr>
        <tr>
          <td><span class="prop">display: flex</span></td>
          <td class="note">Ativa o flexbox no elemento — transforma o elemento em um container flex.</td>
        </tr>
        <tr>
          <td><span>flex-direction</span></td>
          <td class="note">Define a direção dos itens (por exemplo <code>row</code>, <code>column</code>).</td>
        </tr>
        <tr>
          <td><span>flex-wrap</span></td>
          <td class="note">Permite que os itens quebrem para a próxima linha (por exemplo <code>wrap</code>).</td>
        </tr>
        <tr>
          <td><span>justify-content</span></td>
          <td class="note">Alinha os itens ao longo do eixo principal (ex.: <code>center</code>, <code>space-between</code>).</td>
        </tr>
        <tr>
          <td><span>align-items</span></td>
          <td class="note">Alinha os itens ao longo do eixo cruzado (ex.: <code>center</code>, <code>stretch</code>).</td>
        </tr>
        <tr>
          <td><span class="prop">align-content</span></td>
          <td class="note">Alinha linhas múltiplas de itens quando existe espaço extra no eixo cruzado.</td>
        </tr>
        <!-- Section: Items -->
        <tr class="section-row">
          <th colspan="2">🧩 2. Propriedades dos Itens (filhos do container)</th>
        </tr>
        <tr>
          <td><span class="prop">flex-grow</span></td>
          <td class="note">Expande o item proporcionalmente para ocupar espaço disponível.</td>
        </tr>
        <tr>
          <td><span class="prop">flex-shrink</span></td>
          <td class="note">Permite que o item encolha quando não houver espaço suficiente.</td>
        </tr>
        <tr>
          <td><span class="prop">flex-basis</span></td>
          <td class="note">Define o tamanho inicial do item antes de aplicar <code>grow</code> ou <code>shrink</code>.</td>
        </tr>
        <tr>
          <td><span class="prop">flex</span></td>
          <td class="note">Shorthand para combinar <code>flex-grow</code>, <code>flex-shrink</code> e <code>flex-basis</code> (ex.: <code>flex:1 1 200px</code>).</td>
        </tr>
        <tr>
          <td><span class="prop">align-self</span></td>
          <td class="note">Permite alinhar um item individualmente, sobrescrevendo o <code>align-items</code> do container.</td>
        </tr>
        <tr>
          <td><span class="prop">order</span></td>
          <td class="note">Controla a ordem visual dos itens sem alterar o HTML (valores numéricos).</td>
        </tr>
      </tbody>
    </table>
    <h1>🧪 Exemplos Práticos <br>
📍 Centralizando um item no centro</h1>
<pre>
  <code>
    .container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 300px;
  background: #ececec;
}

.item {
  padding: 20px;
  background: #6C63FF;
  color: #fff;
  font-size: 18px;
}
  </code>
</pre>
