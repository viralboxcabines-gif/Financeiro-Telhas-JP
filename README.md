<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#203e5c">
<title>Meu Controle de Telhas</title>
<style>
:root{font-family:Arial,sans-serif;color:#203040;background:#f3f6fa}*{box-sizing:border-box}body{margin:0;padding:16px}.app{max-width:650px;margin:auto}.hero{background:#203e5c;color:white;padding:20px;border-radius:16px;margin-bottom:14px}.hero h1{font-size:21px;margin:0 0 5px}.hero p{margin:0;font-size:13px;opacity:.85}.stats{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:14px}.metric,.panel{background:white;border:1px solid #dce4ed;border-radius:13px;padding:14px}.metric small{display:block;color:#657487}.metric strong{display:block;font-size:20px;margin-top:5px;overflow-wrap:anywhere}.tabs{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:12px}button{border:0;border-radius:9px;padding:12px;font-weight:700;font-size:14px;cursor:pointer}.primary{background:#245783;color:white}.secondary{background:white;color:#203e5c;border:1px solid #d3deea}.danger{background:white;color:#b42318;border:1px solid #e5b7b4}.panel{margin-bottom:12px}.hidden{display:none!important}h2{font-size:18px;margin:0 0 13px}.field{display:flex;flex-direction:column;gap:5px;margin-bottom:11px}.field label{font-size:12px;color:#56677b;font-weight:700}.field input{width:100%;border:1px solid #ccd7e3;border-radius:9px;padding:12px;font-size:16px;background:#fbfcfe;color:#172b40}.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.wide{grid-column:1/-1}.summary{background:#f0f4f8;border-radius:10px;padding:13px;margin:12px 0}.line{display:flex;justify-content:space-between;gap:10px;margin:7px 0;font-size:14px}.profit{font-size:22px;color:#16834a;font-weight:800}.record{background:white;border:1px solid #dce4ed;border-radius:12px;padding:13px;margin-bottom:10px}.muted{font-size:12px;color:#68798d}.actions{display:flex;gap:8px;margin-top:10px}.actions button{flex:1}.note{font-size:12px;color:#68798d;text-align:center;margin:14px 0}.full{width:100%}
</style></head>
<body><main class="app">
<header class="hero"><h1>🏠 MEU CONTROLE DE TELHAS</h1><p>Vendas • Clientes • Custos • Lucros</p></header>
<div class="stats">
<div class="metric"><small>Vendas cadastradas</small><strong id="count">0</strong></div>
<div class="metric"><small>Lucro acumulado</small><strong id="profit">R$ 0,00</strong></div>
<div class="metric"><small>Total vendido</small><strong id="sold">R$ 0,00</strong></div>
<div class="metric"><small>Custos totais</small><strong id="costs">R$ 0,00</strong></div></div>
<div class="tabs"><button id="tab-new" class="primary">＋ Nova venda</button><button id="tab-list" class="secondary">📋 Histórico</button></div>
<section id="new-panel" class="panel">
<h2 id="form-title">Cadastrar nova venda</h2>
<div class="field"><label>Data da venda</label><input id="date" type="date"></div>
<div class="field"><label>Nome do cliente</label><input id="client" placeholder="Nome completo"></div>
<div class="field"><label>Endereço</label><input id="address" placeholder="Rua, número e complemento"></div>
<div class="field"><label>Bairro</label><input id="district" placeholder="Bairro do cliente"></div>
<hr style="border:0;border-top:1px solid #e2e8f0;margin:16px 0">
<h2>Dados do produto</h2>
<div class="field"><label>Produto</label><input id="product" placeholder="Ex.: Telha 6 mm"></div>
<div class="field"><label>Medida</label><input id="measure" placeholder="Ex.: 1,22 x 1,10"></div>
<div class="grid">
<div class="field"><label>Quantidade</label><input id="qty" type="number" min="1" value="1"></div>
<div class="field"><label>Custo unitário (R$)</label><input id="unitcost" inputmode="decimal" placeholder="0,00"></div>
<div class="field"><label>Frete total (R$)</label><input id="freight" inputmode="decimal" placeholder="0,00"></div>
<div class="field"><label>Outros custos (R$)</label><input id="extra" inputmode="decimal" placeholder="0,00"></div>
<div class="field wide"><label>Preço de venda unitário (R$)</label><input id="price" inputmode="decimal" placeholder="0,00"></div></div>
<div class="summary"><b>Resumo automático</b><div class="line"><span>Custo total</span><b id="preview-cost">R$ 0,00</b></div><div class="line"><span>Valor da venda</span><b id="preview-sale">R$ 0,00</b></div><div class="line"><b>Lucro líquido</b><strong id="preview-profit" class="profit">R$ 0,00</strong></div></div>
<button id="save" class="primary full">Salvar venda</button><button id="cancel" class="secondary full hidden" style="margin-top:8px">Cancelar edição</button><p id="error" style="color:#b42318;font-size:13px"></p></section>
<section id="list-panel" class="hidden">
<div class="panel"><h2>Histórico de vendas</h2><div class="field"><label>Pesquisar cliente, produto ou bairro</label><input id="search" placeholder="Digite para pesquisar..."></div><div class="field"><label>Filtrar por mês</label><input id="month" type="month"></div></div>
<div id="records"></div><button id="clear-filter" class="secondary full">Limpar pesquisa e filtro</button></section>
<div class="tabs"><button id="export" class="secondary">⬇ Exportar cópia</button><button id="import" class="secondary">⬆ Importar cópia</button><input id="file" type="file" accept=".json,application/json" class="hidden"></div>
<p id="notice" class="note">Os dados ficam salvos neste navegador e aparelho. Exporte cópias regularmente.</p>
</main>
<script>
(()=>{const $=id=>document.getElementById(id),key='telhas_sales_manager_v1';let rows=[],editing=null;
const today=()=>{let d=new Date();return [d.getFullYear(),String(d.getMonth()+1).padStart(2,'0'),String(d.getDate()).padStart(2,'0')].join('-')};
const money=n=>(Number(n)||0).toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
const val=id=>$(id).value.trim();
const num=id=>{let s=val(id).replace(/\s/g,'');if(s.includes(','))s=s.replace(/\./g,'').replace(',','.');return Number(s)||0};
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const calc=x=>{let cost=x.qty*x.unitcost+x.freight+x.extra,sale=x.qty*x.price;return{cost,sale,profit:sale-cost}};
function persist(){try{localStorage.setItem(key,JSON.stringify(rows));$('notice').textContent='Dados salvos neste aparelho. Exporte uma cópia de segurança.'}catch(e){$('notice').textContent='Não foi possível salvar os dados.'}}
function stats(){let c=0,s=0,p=0;rows.forEach(x=>{let z=calc(x);c+=z.cost;s+=z.sale;p+=z.profit});$('count').textContent=rows.length;$('costs').textContent=money(c);$('sold').textContent=money(s);$('profit').textContent=money(p);$('profit').style.color=p>=0?'#16834a':'#b42318'}
function preview(){let q=Math.max(0,num('qty')),c=q*num('unitcost')+num('freight')+num('extra'),s=q*num('price'),p=s-c;$('preview-cost').textContent=money(c);$('preview-sale').textContent=money(s);$('preview-profit').textContent=money(p);$('preview-profit').style.color=p>=0?'#16834a':'#b42318'}
function show(list){$('new-panel').classList.toggle('hidden',list);$('list-panel').classList.toggle('hidden',!list);$('tab-new').className=list?'secondary':'primary';$('tab-list').className=list?'primary':'secondary';if(list)render()}
function reset(){editing=null;['client','address','district','product','measure','unitcost','freight','extra','price'].forEach(id=>$(id).value='');$('date').value=today();$('qty').value='1';$('form-title').textContent='Cadastrar nova venda';$('save').textContent='Salvar venda';$('cancel').classList.add('hidden');$('error').textContent='';preview()}
function save(){let x={date:val('date'),client:val('client'),address:val('address'),district:val('district'),product:val('product'),measure:val('measure'),qty:num('qty'),unitcost:num('unitcost'),freight:num('freight'),extra:num('extra'),price:num('price')};if(!x.date||!x.client||!x.address||!x.district||!x.product||x.qty<=0){$('error').textContent='Preencha data, cliente, endereço, bairro, produto e quantidade.';return}if([x.unitcost,x.freight,x.extra,x.price].some(v=>v<0)){$('error').textContent='Os valores não podem ser negativos.';return}if(editing!==null)rows[editing]=x;else rows.unshift(x);persist();stats();reset();show(true)}
function render(){let term=val('search').toLocaleLowerCase('pt-BR'),month=val('month');let found=rows.map((x,i)=>({...x,_i:i})).filter(x=>(!month||x.date.startsWith(month))&&(!term||[x.client,x.address,x.district,x.product,x.measure].join(' ').toLocaleLowerCase('pt-BR').includes(term)));$('records').innerHTML=found.length?found.map(x=>{let z=calc(x);return `<article class="record"><div class="line"><b>${esc(x.client)}</b><span class="muted">${esc(x.date.split('-').reverse().join('/'))}</span></div><div style="font-size:14px">${esc(x.address)} • ${esc(x.district)}</div><p style="font-size:14px"><b>${esc(x.product)} ${esc(x.measure)}</b> · ${x.qty} unidades</p><div class="line muted"><span>Custo: ${money(z.cost)}</span><span>Venda: ${money(z.sale)}</span></div><div class="line"><b>Lucro</b><b style="color:${z.profit>=0?'#16834a':'#b42318'}">${money(z.profit)}</b></div><div class="actions"><button class="secondary" data-edit="${x._i}">Editar</button><button class="danger" data-delete="${x._i}">Excluir</button></div></article>`}).join(''):'<div class="panel muted" style="text-align:center">Nenhuma venda encontrada.</div>'}
function edit(i){let x=rows[i];if(!x)return;editing=i;['date','client','address','district','product','measure','qty','unitcost','freight','extra','price'].forEach(k=>$(k).value=x[k]);$('form-title').textContent='Editar venda';$('save').textContent='Salvar alterações';$('cancel').classList.remove('hidden');preview();show(false)}
$('tab-new').onclick=()=>show(false);$('tab-list').onclick=()=>show(true);$('save').onclick=save;$('cancel').onclick=reset;['qty','unitcost','freight','extra','price'].forEach(id=>$(id).addEventListener('input',preview));
$('records').addEventListener('click',e=>{let b=e.target.closest('button');if(!b)return;if(b.dataset.edit!==undefined)edit(+b.dataset.edit);if(b.dataset.delete!==undefined){let i=+b.dataset.delete;if(confirm('Excluir esta venda?')){rows.splice(i,1);persist();stats();render()}}});
$('search').oninput=render;$('month').onchange=render;$('clear-filter').onclick=()=>{$('search').value='';$('month').value='';render()};
$('export').onclick=()=>{let blob=new Blob([JSON.stringify(rows,null,2)],{type:'application/json'}),url=URL.createObjectURL(blob),a=document.createElement('a');a.href=url;a.download='backup-vendas-telhas.json';a.click();URL.revokeObjectURL(url)};
$('import').onclick=()=>$('file').click();$('file').onchange=async e=>{let f=e.target.files[0];if(!f)return;try{let data=JSON.parse(await f.text());if(!Array.isArray(data)||!data.every(x=>x.client&&x.date&&Number(x.qty)>0))throw Error();if(confirm('Importar e substituir os registros atuais?')){rows=data;persist();stats();render()}}catch(err){$('notice').textContent='Arquivo inválido.'}e.target.value=''};
try{let saved=JSON.parse(localStorage.getItem(key)||'[]');if(Array.isArray(saved))rows=saved}catch(e){}$('date').value=today();stats();preview();
})();
</script></body></html>