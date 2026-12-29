[index.html.html](https://github.com/user-attachments/files/36961291/index.html.html)
<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Ziraat Bankası Tarım Kredisi Hesaplama</title>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f4f4ea;--card:#fdfdf8;--ink:#232a1e;--mut:#5d6652;--line:#cecfaf;--soft:#ecedda;--lime:#cbdc6a;--teal:#759ea4;--olive:#a9b671;--dark:#2a4347}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#161b14;--card:#1f261c;--ink:#eef0e2;--mut:#b0b89f;--line:#414a36;--soft:#2b3325;--dark:#1d3236}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 'IBM Plex Sans',system-ui,sans-serif}
main{max-width:900px;margin:auto;padding:18px 12px}
h1{font-size:1.6rem;margin:0 0 8px}h2{font-size:1.15rem;border-left:4px solid var(--olive);padding-left:10px;margin:28px 0 12px}
.box{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(300px,100%),1fr))}
.pad{padding:18px}
.tag{display:inline-block;background:var(--soft);border-radius:20px;padding:3px 10px;font-size:.8rem}
.info{background:var(--soft);border:1px solid var(--line);border-left:4px solid var(--teal);border-radius:8px;padding:10px 12px;margin:12px 0;font-size:.9rem}
button,input,select{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:7px;padding:9px}
button{cursor:pointer}
.pre{display:flex;justify-content:space-between;width:100%;margin-top:8px;gap:8px}
.seg{display:flex;gap:4px;background:var(--soft);padding:4px;border-radius:9px}
.seg button{flex:1;border:0;background:none;padding:8px 4px}
.seg button.on,.chip.on{background:var(--lime);color:#232a1e;font-weight:600}
.chip{margin:0 4px 6px 0;font-size:.85rem;border-radius:20px;padding:5px 11px}
label{display:block;color:var(--mut);font-size:.85rem;margin-top:12px}
label input,label select{width:100%;margin-top:3px;color:var(--ink);font-size:1rem}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:0 12px}
.res{background:var(--dark);color:#f4f6e6}
.res .big{font-size:2.3rem;font-weight:700;color:var(--lime);margin:4px 0}
.res small{color:#c9d6c8}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:14px;border:1px solid #ffffff2e;border-radius:9px;padding:14px;margin:14px 0}
.stats b{display:block;font-size:1.05rem}
.scroll{overflow:auto;max-height:460px}
table{width:100%;border-collapse:collapse}
th,td{padding:8px 10px;border-bottom:1px solid var(--line);text-align:right;white-space:nowrap}
th{background:var(--soft);font-size:.82rem;position:sticky;top:0}
th:first-child,td:first-child{text-align:left}
tfoot td{font-weight:700;border-top:2px solid var(--olive)}
@media(max-width:600px){
#grup{display:grid;grid-template-columns:1fr 1fr}
table,tbody,tfoot,td{display:block}
thead,tr:has(th){display:none}
tr{display:block;padding:8px 0;border-bottom:2px solid var(--line)}
td,td:first-child{display:flex;justify-content:space-between;gap:14px;border:0;padding:3px 14px;white-space:normal;text-align:right}
td::before{content:attr(data-l);color:var(--mut);font-weight:400;text-align:left}
td:empty{display:none}
}
</style>
</head>
<body>
<main>
<div class="box two">
<div class="pad"><h1>Ziraat Bankası Tarım Kredisi Hesaplama</h1><span class="tag">Bağımsız hesaplama aracı</span> <span class="tag">Son güncelleme: 29 Aralık 2026</span>
<div class="info">Hazine faiz destekli yatırım ve işletme kredileri için taksit, BSMV, masraf ve ödeme planını hesaplayın. Bu sayfa bankanın resmî aracı değildir.</div></div>
<div class="pad"><strong>Sık kullanılan krediler</strong><div id="pre"></div></div>
</div>
<div class="info" id="uyari">İndirim oranları <b>31 Aralık 2026’ya kadar</b> kullandırılan krediler içindir.</div>
<h2>Kredi hesaplama</h2>
<div class="box two">
<div class="pad">
<div class="seg" id="grup"></div>
<label>Üretim konusu<select id="k"></select></label>
<div class="seg" id="tur" style="margin-top:12px"></div>
<div class="info" id="bilgi"></div>
<div id="chips"></div>
<label>Kredi tutarı (TL)<input id="a" inputmode="numeric" value="1.000.000"></label>
<div class="cols">
<label>Yaşınız<input id="yas" type="number" value="40"></label>
<label>Vade<select id="v"></select></label>
<label>Anapara ödemesiz<select id="o"><option value="0">Yok</option><option value="1" selected>1 yıl</option><option value="2">2 yıl</option></select></label>
<label>Ödeme sıklığı<select id="s"><option value="12">Yılda bir</option><option value="6">6 ayda bir</option><option value="3">3 ayda bir</option><option value="1">Aylık</option></select></label>
<label>Ödeme şekli<select id="m"><option value="t">Eşit taksit</option><option value="a">Eşit anapara</option></select></label>
<label>Cari faiz (yıllık %)<input id="c" type="number" step="0.25" min="0" value="37"></label>
<label>BSMV (%)<input id="b" type="number" step="1" min="0" value="15"></label>
</div>
</div>
<div class="pad res" id="sonuc" aria-live="polite"></div>
</div>
<h2>Ödeme planı</h2>
<div class="box scroll" id="plan"></div>
<h2>Banka bilgileri</h2>
<div class="box scroll" id="oran"></div>
<div class="box scroll" id="yasT" style="margin-top:12px"><table><tr><th>Yaş</th><th>Masraf (hayat sigortası, TARSİM, komisyon, tahsis ücreti)</th></tr><tr><td>18–40</td><td>%5</td></tr><tr><td>41–55</td><td>%7</td></tr><tr><td>56–65</td><td>%9</td></tr></table></div>
<div class="info">Sonuçlar tahminidir; bağlayıcı olan bankanın ödeme planıdır. İndirim oranları ve limitler ikincil kaynaklardan derlenmiştir. Masraf kredi başında bir kez, BSMV ödediğiniz faiz üzerinden hesaplanır. Faiz gün bazlı değil dönemliktir.</div>
</main>
<script>
const G=['Kadın / genç çiftçi',15,15],O=['1. derece tarımsal örgüt',10,10],P=['Planlı üretim',20,20],S=['Sözleşmeli üretim',0,15],A=['Atıl işletme alımı',10,0],Y=['Kendi yemini üretme / mera',0,5],E=['Yenilenebilir / atık enerji',5,5],B=['Organize tarım bölgesi',15,15],M=['Yurt içinde üretilen makine',25,0],H=['Yurt içinde doğan hayvan',5,5];
// [ad, üst limit, yatırım indirimi, işletme indirimi, ek kriterler, yatırım tavanı]
const K=[
['Sütçü ve kombine sığır',6e7,50,50,[P,S,A,Y,H,G,E,B,O]],
['Büyükbaş besiciliği',4e7,50,50,[P,S,A,Y,['Yurt içinde doğan hayvan',0,5],G,E,B,O]],
['Küçükbaş hayvancılık',5e7,75,75,[P,S,A,Y,G,E,['Islah programı koç/teke',5,5],B,O]],
['Hastalıktan ari hayvancılık',8e7,70,70,[S,['AB onaylı süt çiftliği',5,5],H,G,E,B,O]],
['Arıcılık',1e7,50,50,[S,['Gezginci arıcılık',10,10],G,O],85],
['Kanatlı',2e7,25,50,[P,S,['Damızlık yetiştiriciliği',25,25],A,G,E,['Yerli hat',10,10],O]],
['Su ürünleri',4e7,50,50,[P,S,['Su ürünleri yetiştiriciliği',10,10],G,E,['12 m altı avcılık gemisi',10,10],['Kooperatif / birlik üyeliği',10,10],B,O]],
['Kapalı ortamda bitkisel üretim',1e8,50,50,[S,['Yurt içi sertifikalı tohum/fide',10,10],['Organik / iyi tarım',5,0],G,['Yenilenebilir enerji',20,20],['Yağmur suyu hasadı',10,0],B,O]],
['Temel hayvansal üretim',0,50,50,[P,S,A,Y,H,G,E,O]],
['Temel bitkisel üretim (300 bin TL’ye kadar)',3e5,100,100,[]],
['Traktör',2e6,25,null,[M,O]],
['Tarım makineleri (traktör hariç)',1e7,50,null,[M,O]],
['Basınçlı sulama',15e6,75,null,[M]],
['Arazi alımı',1e7,25,null,[]]];

const $=id=>document.getElementById(id),tl=n=>n.toLocaleString('tr-TR',{maximumFractionDigits:0})+' TL',yz=n=>'%'+n.toLocaleString('tr-TR',{maximumFractionDigits:2});
const GR=[['Hayvancılık',[0,1,2,3,4,5,6,8]],['Bitkisel',[7,9]],['Makine / sulama',[10,11,12]],['Arazi',[13]]],PRE=[2,1,10];
let k=0,t='y',x=[];
const op=(a,v)=>a.map(([d,l])=>`<option value="${d}"${d==v?' selected':''}>${l}</option>`).join('');
$('v').innerHTML=op([1,2,3,4,5,6,7].map(n=>[n,n+' yıl']),5);
function sec(n){k=n;t='y';x=[];ciz()}
function ciz(){
const K_=K[k],g=GR.findIndex(a=>a[1].includes(k));
$('grup').innerHTML=GR.map((a,i)=>`<button data-g="${i}" class="${i==g?'on':''}">${a[0]}</button>`).join('');
$('k').innerHTML=op(GR[g][1].map(i=>[i,K[i][0]]),k);
$('tur').innerHTML=`<button data-t="y" class="${t=='y'?'on':''}">Yatırım</button>`+(K_[3]!=null?`<button data-t="i" class="${t=='i'?'on':''}">İşletme</button>`:'');
$('chips').innerHTML=K_[4].map((e,j)=>{const d=e[t=='y'?1:2];return d?`<button class="chip${x.includes(j)?' on':''}" data-x="${j}" aria-pressed="${x.includes(j)}">${e[0]} +${d}</button>`:''}).join('');
yaz()}
function yaz(){
const K_=K[k],y=t=='y',P=+$('a').value.replace(/\D/g,''),yas=+$('yas').value,c=Math.max(0,+$('c').value)/100,b=Math.max(0,+$('b').value)/100;
const d=Math.min(K_[y?2:3]+x.reduce((s,j)=>s+K_[4][j][y?1:2],0),y&&K_[5]||100)/100;
let r=c*(1-d);if(k==8)r=P>3e5?r*(P-3e5)/P:0;
$('bilgi').innerHTML=`Faiz indirimi: <b>${yz(d*100)}</b>${k==8?' (ilk 300.000 TL faizsiz)':''}. Net yıllık faiz: <b>${yz(r*100)}</b>.${K_[1]?' Üst limit: '+tl(K_[1])+'.':''}${K_[1]&&P>K_[1]?' <b>Tutar limiti aşıyor.</b>':''}`;
$('pre').innerHTML=PRE.map(i=>`<button class="pre" data-p="${i}"><span>${K[i][0]}</span><b>${yz(c*(100-K[i][2]))} yıllık</b></button>`).join('');
if(!(P>0)||!(yas>=18&&yas<=65)){$('sonuc').innerHTML='<p>Hesaplama için kredi tutarını ve 18–65 arasında bir yaş girin.</p>';$('plan').innerHTML='';return}
const step=+$('s').value,v=+$('v').value,n=v*12/step,o=Math.min(+$('o').value,v-1),g=o*12/step,m=n-g,per=r*step/12,pb=per*(1+b),tak=pb?P*pb/(1-Math.pow(1+pb,-m)):P/m;
let bal=P,F=0,B=0,tam=0,R=[];
for(let i=1;i<=n;i++){const f=bal*per,bs=f*b,an=i<=g?0:$('m').value=='a'||!pb?P/m:tak-f-bs;tam+=bal*c*step/12;bal=Math.max(0,bal-an);F+=f;B+=bs;R.push([i*step,an,f,bs,an+f+bs,bal])}
const mo=yas<=40?5:yas<=55?7:9,M=P*mo/100;
let lo=0,hi=100;for(let i=0;i<80;i++){const z=(lo+hi)/2;R.reduce((s,w)=>s+w[4]/Math.pow(1+z,w[0]/12),0)>P-M?lo=z:hi=z}
const ad={12:'yıllık',6:'6 aylık',3:'3 aylık',1:'aylık'}[step],st=(l,v)=>`<div><small>${l}</small><b>${v}</b></div>`;
$('sonuc').innerHTML=`<small>TAHMİNİ ${ad.toLocaleUpperCase('tr-TR')} TAKSİT (BSMV dahil)</small><div class="big">${tl(R[g][4])}</div><small>${g?'Ödemesiz dönem taksiti: '+tl(R[0][4])+'. ':''}${$('m').value=='a'?'Taksit her dönem azalır. ':''}${+$('o').value>o?'Ödemesiz süre vadeye göre kısaltıldı.':''}</small><div class="stats">`+
st('Toplam geri ödeme',tl(P+F+B))+st('Toplam faiz',tl(F))+st('BSMV ('+yz(b*100)+')',tl(B))+st('Masraf ('+yz(mo)+')',tl(M))+st('Elinize geçen',tl(P-M))+st('Toplam maliyet',tl(F+B+M))+st('Yıllık efektif maliyet',yz(lo*100))+st('Faiz desteği kazancı',tl(tam-F))+'</div><small>Maliyet = faiz + BSMV + masraf.</small>';
const tr=a=>'<tr>'+a.map(q=>`<td>${q}</td>`).join('')+'</tr>';
$('plan').innerHTML='<table><thead><tr>'+['Taksit','Ay','Anapara','Faiz','BSMV','Taksit tutarı','Kalan anapara'].map(h=>`<th>${h}</th>`).join('')+'</tr></thead><tbody>'+R.map((w,i)=>tr([i+1,w[0],...w.slice(1).map(tl)])).join('')+'</tbody><tfoot>'+tr(['Toplam','',tl(P),tl(F),tl(B),tl(P+F+B),''])+'</tfoot></table>';etiket('plan')}
$('oran').innerHTML='<table><tr><th>Konu</th><th>Yatırım indirimi</th><th>İşletme indirimi</th><th>Üst limit</th></tr>'+K.map(a=>`<tr><td>${a[0]}</td><td>${yz(a[2])}</td><td>${a[3]==null?'-':yz(a[3])}</td><td>${a[1]?tl(a[1]):'-'}</td></tr>`).join('')+'</table>';
function etiket(id){const q=$(id).querySelector('table');if(!q)return;const h=[...q.rows[0].cells].map(c=>c.textContent);[...q.rows].slice(1).forEach(r=>[...r.cells].forEach((c,i)=>c.dataset.l=h[i]))}
etiket('oran');etiket('yasT');
document.addEventListener('click',e=>{const q=e.target.closest('button');if(!q)return;const d=q.dataset;
if(d.g)sec(GR[d.g][1][0]);else if(d.p)sec(+d.p);else if(d.t){t=d.t;ciz()}else if(d.x){const j=+d.x;x=x.includes(j)?x.filter(i=>i!=j):[...x,j];ciz()}});
document.addEventListener('input',e=>{if(e.target.id=='k')sec(+e.target.value);else yaz()});
$('a').addEventListener('change',e=>{e.target.value=(+e.target.value.replace(/\D/g,'')).toLocaleString('tr-TR')});
if(new Date()>new Date('2026-12-31T23:59:59+03:00'))$('uyari').innerHTML='<b>Dikkat:</b> İndirim oranlarının dönemi 31 Aralık 2026’da sona erdi. Güncel kararı kontrol edin.';
ciz();
</script>
</body>
</html>
