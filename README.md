# Recipe-Shopping-List-Generator
it makes the user to generate the items required for preparing certain recipe 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>✨ Smart Recipe Shopping List 🛒</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
* { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }

/* 🎨 Theme Variable Configurations */
body {
  --bg-gradient: linear-gradient(135deg, #ff9a9e, #fad0c4, #a18cd1);
  --panel-bg: rgba(255, 255, 255, 0.25);
  --text-color: #ffffff;
  --item-bg: rgba(255, 255, 255, 0.9);
  --item-text: #333333;
  --glow-color: #ffffff;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  overflow-x: hidden;
  background: var(--bg-gradient);
  transition: background 0.5s ease;
}

body[data-theme="night"] {
  --bg-gradient: linear-gradient(135deg, #141e30, #243b55);
  --panel-bg: rgba(0, 0, 0, 0.4);
  --text-color: #e0e0e0;
  --item-bg: rgba(255, 255, 255, 0.15);
  --item-text: #ffffff;
  --glow-color: #00d2ff;
}
body[data-theme="forest"] {
  --bg-gradient: linear-gradient(135deg, #11998e, #38ef7d);
  --panel-bg: rgba(255, 255, 255, 0.2);
  --text-color: #ffffff;
  --item-bg: rgba(255, 255, 255, 0.9);
  --item-text: #115e59;
  --glow-color: #a7f3d0;
}
body[data-theme="cyber"] {
  --bg-gradient: linear-gradient(135deg, #0f0c20, #15102a);
  --panel-bg: rgba(255, 0, 128, 0.05);
  --text-color: #39ff14;
  --item-bg: rgba(20, 15, 40, 0.85);
  --item-text: #39ff14;
  --glow-color: #ff007f;
}

/* 🎬 Fade-Out Intro Screen Layer */
#pureCssIntro {
  position: fixed;
  top: 0; left: 0; width: 100%; height: 100%;
  background: #111116;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 15px;
  z-index: 999999;
  animation: introFadeOut 0.4s ease 1s forwards; /* Shortened to 1 second */
}

.intro-logo { font-size: 75px; animation: bounceLogo 1s ease infinite alternate; }
.intro-title { color: #ffffff; font-size: 32px; font-weight: 700; letter-spacing: 1.5px; }
.intro-subtitle { color: rgba(255, 255, 255, 0.4); font-size: 14px; }

@keyframes bounceLogo {
  from { transform: scale(0.9) translateY(0); }
  to { transform: scale(1.02) translateY(-10px); }
}
@keyframes introFadeOut {
  to { opacity: 0; transform: scale(1.05); visibility: hidden; pointer-events: none; }
}

/* Dashboard Card */
.container {
  width: 95%;
  max-width: 900px;
  padding: 35px;
  border-radius: 25px;
  background: var(--panel-bg);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.25);
  border: 1px solid rgba(255,255,255,0.2);
  opacity: 0;
  transform: scale(0.95);
  animation: appReveal 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) 1.2s forwards;
}

@keyframes appReveal {
  to { opacity: 1; transform: scale(1); }
}

h1 {
  text-align: center;
  color: #fff;
  margin-bottom: 25px;
  font-weight: 700;
  letter-spacing: 1px;
  animation: pulseGlow 2s infinite alternate;
}

@keyframes pulseGlow {
  from { text-shadow: 0 0 8px var(--glow-color), 0 0 15px var(--glow-color); }
  to { text-shadow: 0 0 15px var(--glow-color), 0 0 30px var(--glow-color); }
}

.top { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 5px; position: relative;}
input, select, button { padding: 14px; border: none; border-radius: 14px; outline: none; font-size: 14px;}
input, select { flex: 1; min-width: 200px; background: rgba(255, 255, 255, 0.95); color: #333; font-weight: 500;}

select { cursor: pointer; }
select option { background-color: #ffffff; color: #333333; }

.generate { background: #ff4081; color: white; }
.theme { background: #673ab7; color: white; }
.clear { background: #e53935; color: white; }
.print { background: #ff9800; color: white; }

.counter { margin: 20px 0 10px 0; color: var(--text-color); font-weight: 600; font-size: 15px; display: flex; gap: 15px; flex-wrap: wrap;}
.counter span { background: rgba(0,0,0,0.15); padding: 2px 10px; border-radius: 20px; }

button { cursor: pointer; font-weight: 600; transition: all 0.25s ease; display: inline-flex; align-items: center; gap: 6px; justify-content: center;}
button:hover { transform: translateY(-3px); box-shadow: 0 5px 15px rgba(0,0,0,0.15); }

ul { margin-top: 10px; }
li {
  list-style: none; background: var(--item-bg); color: var(--item-text); margin: 10px 0; padding: 14px 18px; border-radius: 14px;
  display: flex; justify-content: space-between; align-items: center; box-shadow: 0 4px 10px rgba(0,0,0,0.05);
}

.item-text { display: flex; align-items: center; gap: 12px; flex: 1; font-weight: 500;}
.checked-text { text-decoration: line-through; opacity: 0.5; }
.delete-btn { background: none; border: none; cursor: pointer; font-size: 18px;}
input[type="checkbox"] { transform: scale(1.3); cursor: pointer; accent-color: #ff4081; }
</style>
</head>
<body>

<div id="pureCssIntro">
  <div class="intro-logo">🍲</div>
  <div class="intro-title">Smart Recipe Kitchen</div>
  <div class="intro-subtitle">Preparing your digital chef dashboard...</div>
</div>

<div class="container">
  <h1>🍲 Smart Recipe Shopping List 🛒</h1>

  <div class="top">
    <input id="search" placeholder="🔍 Search recipes...">
    <select id="recipeSelect">
      <option value="">Select Recipes 👇</option>
    </select>
    <button class="generate" onclick="addRecipe()">✨ Add Recipe</button>
    <button class="theme" id="themeBtn" onclick="cycleTheme()">🌸 Theme: Rose</button>
  </div>

  <div class="counter">
    <div>📊 Recipes Added: <span id="recipeCount">0</span></div> 
    <div>🛍️ Items Checked: <span id="itemCount">0 / 0</span></div>
  </div>

  <ul id="shoppingList"></ul>

  <div class="top" style="margin-top:20px">
    <button class="clear" onclick="clearList()">🗑️ Clear All</button>
    <button class="print" onclick="window.print()">🖨️ Print List</button>
  </div>
</div>

<script>
// Prevent potential errors if localStorage issues persist
try { localStorage.clear(); } catch(e) {}

const recipes = {
  "🍝 Pasta": ["500g Pasta", "🍅 Tomato Sauce", "🧀 Cheese", "🧄 Garlic", "🫒 Olive Oil"],
  "🍕 Pizza": ["🍕 Pizza Base", "🧀 Cheese", "🍅 Tomato Sauce", "🫑 Capsicum", "🧅 Onion"],
  "🥗 Salad": ["🥬 Lettuce", "🍅 Tomato", "🥒 Cucumber", "🫒 Olive Oil", "🧂 Pepper"],
  "🍚 Fried Rice": ["🌾 Rice", "🥕 Carrot", "<tool_call> Capsicum", "🧅 Onion", "🍾 Soy Sauce"],
  "🍔 Burger": ["🥯 Burger Buns", "🥩 Cutlet", "🧀 Cheese", "🍅 Tomato", "🥬 Lettuce","pepper"],
  "🍜 Maggi": ["🍜 Maggi", "💧 Water", "🧅 Onion", "🍅 Tomato", "🌶️ Schezwan Sauce"],
  "🍋 Pulihora": ["🌾 Rice", "🫘 Tamarind", "🥜 Groundnuts", "💛 Turmeric", "🌿 Curry Leaves","oil","salt","hing"],
  "🥙 Pani Puri": ["🧆 Puri", "🥔 Potato", "🥣 Boondi", "🌿 Mint Chutney", "🥣 Tamarind Water"],
  "🧀 Paneer Masala": ["🧀 Paneer", "🧅 Onion", "🍅 Tomato", "🥛 Cream", "🥜 Cashews"],
  "🥬 Cabbage 65": ["🥬 Cabbage", "🌾 Corn Flour", "🌾 Rice Flour", "🌶️ Chilli", "🛢️ Oil"],
  "🥟 Samosa": ["🌾 Flour", "🥔 Potato", "𫛛 Peas", "🌶️ Spices", "🛢️ Oil"],
  "🎂 Cake": ["🌾 Flour", "🍬 Sugar", "🧈 Butter", "🥛 Milk", "🧪 Vanilla"],
  "🎂 Cupcake": ["🧁 Cupcake Base", "🍬 Sugar", "🧁 Icing Cream", "🧪 Vanilla Essence"],
  "🥞 Masala Dosa": ["🌾 Rice", "🫘 Urad Dal", "🥔 Potatoes", "🧅 Onion", "𫛛 Mustard Seeds"],
  "🥥 Coconut Rice": ["🌾 Rice", "🥥 Coconut", "🥜 Groundnuts", "𫛛 Mustard Seeds", "🌿 Curry Leaves"]
};

let activeRecipes = [];
let shoppingListItems = [];

const themes = [
  { value: 'rose', label: '🌸 Theme: Rose' },
  { value: 'night', label: '🌃 Theme: Night' },
  { value: 'forest', label: '🌿 Theme: Emerald' },
  { value: 'cyber', label: '⚡ Theme: Cyber' }
];
let currentThemeIndex = 0;

let select, search;

// Run as soon as the DOM tree is built
window.addEventListener('DOMContentLoaded', () => {
  select = document.getElementById("recipeSelect");
  search = document.getElementById("search");

  populateDropdown();

  search.addEventListener('input', (e) => {
    populateDropdown(e.target.value);
  });
  
  updateUI();
});

function populateDropdown(filterText = ""){
  if (!select) return;
  const currentSelection = select.value;
  select.innerHTML = '<option value="">Select Recipes 👇</option>';

  Object.keys(recipes).forEach(r => {
    if(r.toLowerCase().includes(filterText.toLowerCase())){
      const o = document.createElement("option");
      o.value = r;
      o.textContent = r;
      select.appendChild(o);
    }
  });

  if ([...select.options].some(o => o.value === currentSelection)) {
    select.value = currentSelection;
  }
}

function addRecipe(){
  const val = select.value;
  if(!val){ alert("Please select a recipe from the list first! 🤔"); return; }

  if(!activeRecipes.includes(val)){
    activeRecipes.push(val);
    recipes[val].forEach(item => {
      if(!shoppingListItems.some(i => i.name === item)){
        shoppingListItems.push({ name: item, checked: false });
      }
    });
    updateUI();
    select.value = "";
  } else {
    alert("This recipe is already added! 🍳");
  }
}

function toggleItem(index){
  shoppingListItems[index].checked = !shoppingListItems[index].checked;
  updateUI();
}

function deleteItem(index){
  shoppingListItems.splice(index, 1);
  activeRecipes = activeRecipes.filter(recipe => 
    recipes[recipe].some(item => shoppingListItems.some(i => i.name === item))
  );
  updateUI();
}

function clearList() {
  activeRecipes = [];
  shoppingListItems = [];
  updateUI();
}

function cycleTheme() {
  currentThemeIndex = (currentThemeIndex + 1) % themes.length;
  const currentTheme = themes[currentThemeIndex];
  document.body.setAttribute('data-theme', currentTheme.value);
  document.getElementById('themeBtn').textContent = currentTheme.label;
}

function updateUI(){
  const list = document.getElementById("shoppingList");
  if (!list) return;
  list.innerHTML = "";

  shoppingListItems.forEach((item, index) => {
    const li = document.createElement("li");
    li.innerHTML = `
      <div class="item-text ${item.checked ? 'checked-text' : ''}">
        <input type="checkbox" ${item.checked ? 'checked' : ''} onchange="toggleItem(${index})">
        <span>${item.name}</span>
      </div>
      <button class="delete-btn" onclick="deleteItem(${index})">❌</button>
    `;
    list.appendChild(li);
  });

  const checkedCount = shoppingListItems.filter(i => i.checked).length;
  document.getElementById("recipeCount").textContent = activeRecipes.length;
  document.getElementById("itemCount").textContent = `${checkedCount} / ${shoppingListItems.length}`;
}
</script>
</body>
</html>
