// Dark Mode
function toggleMode(){
document.body.classList.toggle("dark");
localStorage.setItem("mode",document.body.classList.contains("dark"));
}

if(localStorage.getItem("mode")==="true"){
document.body.classList.add("dark");
}

// Scroll Animation
const cards=document.querySelectorAll(".card");
window.addEventListener("scroll",()=>{
cards.forEach(card=>{
const top=card.getBoundingClientRect().top;
if(top<window.innerHeight-100){
card.classList.add("show");
}
});
});