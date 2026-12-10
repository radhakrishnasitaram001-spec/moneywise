(() => {
  "use strict";
  const STORAGE_KEY = "moneywise.iaib2026.v1";
  const COLORS = ["#1b9b72","#6f87dd","#ed9958","#a58bd9","#e5bd54","#79a9b8"];
  const $ = (id) => document.getElementById(id);
  let entries = [];
  let goal = null;
  let editingId = null;
  let toastTimer;

  const money = (n) => new Intl.NumberFormat("en-IN",{style:"currency",currency:"INR",maximumFractionDigits:2}).format(Number(n)||0);
  const localDate = (date = new Date()) => {
    const d = new Date(date.getTime() - date.getTimezoneOffset()*60000);
    return d.toISOString().slice(0,10);
  };
  const parseDate = (s) => new Date(`${s}T00:00:00`);
  const daysBetween = (a,b) => Math.max(0,Math.ceil((parseDate(b)-parseDate(a))/86400000));
  const escapeHTML = (s) => String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
  function load(){
    try { const saved=JSON.parse(localStorage.getItem(STORAGE_KEY)||"{}"); entries=Array.isArray(saved.entries)?saved.entries:[]; goal=saved.goal||null; }
    catch { entries=[]; goal=null; }
  }
  function persist(){ localStorage.setItem(STORAGE_KEY,JSON.stringify({entries,goal})); }
  function notify(message){ const t=$("toast");t.textContent=message;t.classList.add("show");clearTimeout(toastTimer);toastTimer=setTimeout(()=>t.classList.remove("show"),2300); }
  function totals(){
    const income=entries.filter(e=>e.type==="in").reduce((s,e)=>s+e.amount,0);
    const expense=entries.filter(e=>e.type==="out").reduce((s,e)=>s+e.amount,0);
    return {income,expense,balance:income-expense};
  }
  function render(){
    const t=totals();
    $("balanceValue").textContent=money(t.balance);$("incomeValue").textContent=money(t.income);$("expenseValue").textContent=money(t.expense);
    renderChart(t.expense);renderGoal();renderAlerts(t);renderEntries();
  }
  function renderChart(total){
    $("chartTotal").textContent=money(total);
    const categories={};
    entries.filter(e=>e.type==="out").forEach(e=>categories[e.category]=(categories[e.category]||0)+e.amount);
    const sorted=Object.entries(categories).sort((a,b)=>b[1]-a[1]);
    if(!sorted.length){$("donutChart").style.background="conic-gradient(#e8edf1 0 100%)";$("categoryLegend").innerHTML='<div class="empty-legend">Your spending categories will appear here.</div>';return;}
    let start=0;const stops=sorted.map(([name,value],i)=>{const end=start+value/total*100;const part=`${COLORS[i%COLORS.length]} ${start}% ${end}%`;start=end;return part;});
    $("donutChart").style.background=`conic-gradient(${stops.join(",")})`;
    $("categoryLegend").innerHTML=sorted.map(([name,value],i)=>`<div class="legend-item"><span class="legend-name"><i class="legend-dot" style="background:${COLORS[i%COLORS.length]}"></i>${escapeHTML(name)}</span><strong>${Math.round(value/total*100)}%</strong></div>`).join("");
  }
  function renderGoal(){
    const has=!!goal;$("goalEmpty").classList.toggle("hidden",has);$("goalDetails").classList.toggle("hidden",!has);
    if(!has)return;
    const saved=Math.max(0,totals().balance),target=goal.amount,pct=Math.min(100,saved/target*100),today=localDate(),remaining=Math.max(0,target-saved),days=daysBetween(today,goal.date);
    $("goalName").textContent=goal.title;$("goalSaved").textContent=money(saved);$("goalTarget").textContent=money(target);$("goalProgress").style.width=`${pct}%`;$("progressPercent").textContent=`${Math.floor(pct)}% saved`;$("goalDate").textContent=`By ${parseDate(goal.date).toLocaleDateString("en-IN",{day:"numeric",month:"short",year:"numeric"})}`;
    if(remaining===0)$("goalMessage").textContent="You reached your savings target. Great work!";
    else if(days===0)$("goalMessage").textContent="Your target date is today or has passed. Review your goal date to make a new plan.";
    else $("goalMessage").textContent=`Save ${money(remaining/days)} a day to reach your goal in ${days} day${days===1?"":"s"}.`;
  }
  function renderAlerts(t){
    const cards=[];
    if(goal){const remaining=Math.max(0,goal.amount-Math.max(0,t.balance)),days=daysBetween(localDate(),goal.date);let msg=remaining===0?"Your savings target is complete.":days>0?`Save ${money(remaining/days)} a day to reach your goal in ${days} days.`:"Your goal date is today or has passed. Update it to make a new plan.";cards.push(["◎","Your savings plan",msg]);}
    else cards.push(["◎","Make a savings plan","Set a target amount and date to see how much you need to save each day."]);
    const spent=entries.filter(e=>e.type==="out").reduce((s,e)=>s+e.amount,0);
    const cats={};entries.filter(e=>e.type==="out").forEach(e=>cats[e.category]=(cats[e.category]||0)+e.amount);
    const top=Object.entries(cats).sort((a,b)=>b[1]-a[1])[0];
    if(top&&spent>0)cards.push(["✦","Your biggest spending category",`${top[0]} are ${Math.round(top[1]/spent*100)}% of your spending (${money(top[1])}).`]);
    else cards.push(["✦","Spending breakdown","Record an expense to see which category takes the biggest share of your spending."]);
    $("alertsList").innerHTML=cards.map(([icon,title,msg])=>`<div class="alert-card"><span class="alert-symbol">${icon}</span><div><strong>${escapeHTML(title)}</strong><p>${escapeHTML(msg)}</p></div></div>`).join("");
  }
  function renderEntries(){
    const q=$("searchInput").value.trim().toLowerCase(),cat=$("categoryFilter").value,from=$("fromDate").value,to=$("toDate").value;
    const filtered=[...entries].filter(e=>(!cat||e.category===cat)&&(!from||e.date>=from)&&(!to||e.date<=to)&&(!q||`${e.note} ${e.category}`.toLowerCase().includes(q))).sort((a,b)=>b.date.localeCompare(a.date)||b.createdAt-a.createdAt);
    $("recordCount").textContent=`${filtered.length} record${filtered.length===1?"":"s"}`;
    if(!filtered.length){$("transactionRows").innerHTML=`<tr><td colspan="5" class="empty-row"><div class="empty-icon">↕</div><strong>${entries.length?"No matching transactions":"No transactions yet"}</strong><p>${entries.length?"Try changing your filters.":"Add your first entry to see it here."}</p></td></tr>`;return;}
    $("transactionRows").innerHTML=filtered.map(e=>`<tr><td><div class="transaction-name"><span class="transaction-symbol ${e.type==="out"?"out":""}">${e.type==="in"?"↙":"↗"}</span><span><strong>${escapeHTML(e.note||e.category)}</strong><small>${e.type==="in"?"Money received":"Money spent"}</small></span></div></td><td>${parseDate(e.date).toLocaleDateString("en-IN",{day:"numeric",month:"short",year:"numeric"})}</td><td><span class="category-chip">${escapeHTML(e.category)}</span></td><td class="align-right ${e.type==="in"?"amount-in":"amount-out"}">${e.type==="in"?"+":"−"}${money(e.amount)}</td><td><div class="row-actions"><button class="icon-btn" data-edit="${e.id}" aria-label="Edit transaction">✎</button><button class="icon-btn" data-delete="${e.id}" aria-label="Delete transaction">×</button></div></td></tr>`).join("");
  }
  function openEntry(id=null){
    editingId=id;$("entryForm").reset();$("entryError").textContent="";$("entryDate").value=localDate();$("entryModalTitle").textContent=id?"Edit transaction":"Add transaction";$("saveEntryBtn").textContent=id?"Save changes":"Save transaction";
    if(id){const e=entries.find(x=>x.id===id);if(!e)return;$(`input[name="type"][value="${e.type}"]`).checked=true;$("entryDate").value=e.date;$("entryCategory").value=e.category;$("entryAmount").value=e.amount;$("entryNote").value=e.note||"";}
    $("entryModal").classList.remove("hidden");
  }
  function closeModal(id){$(id).classList.add("hidden");}
  $("entryForm").addEventListener("submit",e=>{
    e.preventDefault();const date=$("entryDate").value,type=document.querySelector('input[name="type"]:checked').value,category=$("entryCategory").value,amount=Number($("entryAmount").value),note=$("entryNote").value.trim(),today=localDate();
    if(!date||!category||!$("entryAmount").value.trim()){ $("entryError").textContent="Please complete all required fields.";return;}
    if(Number.isNaN(parseDate(date).getTime())||date>today){$("entryError").textContent="Please enter a valid date that is not in the future.";return;}
    if(!Number.isFinite(amount)||amount<=0){$("entryError").textContent="Amount must be a positive number greater than zero.";return;}
    if(editingId){const i=entries.findIndex(x=>x.id===editingId);if(i>=0)entries[i]={...entries[i],date,type,category,amount,note};}
    else entries.push({id:`${Date.now()}-${Math.random().toString(16).slice(2)}`,date,type,category,amount,note,createdAt:Date.now()});
    persist();render();closeModal("entryModal");notify(editingId?"Transaction updated":"Transaction saved");
  });
  $("transactionRows").addEventListener("click",e=>{
    const edit=e.target.closest("[data-edit]"),del=e.target.closest("[data-delete]");
    if(edit)openEntry(edit.dataset.edit);
    if(del){const item=entries.find(x=>x.id===del.dataset.delete);if(item&&confirm("Delete this transaction? This cannot be undone.")){entries=entries.filter(x=>x.id!==item.id);persist();render();notify("Transaction deleted");}}
  });
  function openGoal(){ $("goalError").textContent="";$("goalTitleInput").value=goal?.title||"";$("goalAmountInput").value=goal?.amount||"";$("goalDateInput").value=goal?.date||localDate();$("goalModalTitle").textContent=goal?"Edit your savings goal":"Set your savings goal";$("goalModal").classList.remove("hidden");}
  $("goalForm").addEventListener("submit",e=>{
    e.preventDefault();const title=$("goalTitleInput").value.trim(),amount=Number($("goalAmountInput").value),date=$("goalDateInput").value;
    if(!title||!date||!$("goalAmountInput").value.trim()){$("goalError").textContent="Please complete all required fields.";return;}
    if(!Number.isFinite(amount)||amount<=0){$("goalError").textContent="Target amount must be greater than zero.";return;}
    if(!date||Number.isNaN(parseDate(date).getTime())){$("goalError").textContent="Please choose a valid target date.";return;}
    goal={title,amount,date};persist();render();closeModal("goalModal");notify("Savings goal saved");
  });
  $("addTopBtn").addEventListener("click",()=>openEntry());$("addListBtn").addEventListener("click",()=>openEntry());
  $("setGoalBtn").addEventListener("click",openGoal);$("editGoalBtn").addEventListener("click",openGoal);
  document.querySelectorAll("[data-close]").forEach(b=>b.addEventListener("click",()=>closeModal(b.dataset.close)));
  document.querySelectorAll(".modal-backdrop").forEach(m=>m.addEventListener("click",e=>{if(e.target===m)closeModal(m.id);}));
  ["searchInput","categoryFilter","fromDate","toDate"].forEach(id=>$(id).addEventListener(id==="searchInput"?"input":"change",renderEntries));
  $("clearFilters").addEventListener("click",()=>{$("searchInput").value="";$("categoryFilter").value="";$("fromDate").value="";$("toDate").value="";renderEntries();});
  $("toDate").addEventListener("change",()=>{if($("fromDate").value&&$("toDate").value&&$("toDate").value<$("fromDate").value){$("toDate").setCustomValidity("End date must be on or after start date.");$("toDate").reportValidity();}else $("toDate").setCustomValidity("");});
  document.addEventListener("keydown",e=>{if(e.key==="Escape")document.querySelectorAll(".modal-backdrop:not(.hidden)").forEach(m=>closeModal(m.id));});
  load();render();
})();