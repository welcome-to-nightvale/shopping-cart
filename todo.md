
-fix remove from cart function
-some sort of resolution to purchasing ?? "yay thank you for buying"
-add homepage
-add item not in stock notification





data-category = ""

function filterByCat(category) {
    document.querySelectorAll(".card").forEach((card) => {
        let cardCat = card.getAttribute("data-category");
        if(cardCat ===category) {
            card.style.display = "flex";
        } else {
            card.style.display = "none"
        }
    })
}

container.innerHTML