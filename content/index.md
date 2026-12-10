---js
const eleventyNavigation = {
	key: "Home",
	order: 1,
	// Shown as a tooltip when hovering over "Home" in the menu, only while on this page
	excerpt: "Click for more ASCII art!"
};
---
<script type="module" src="https://www.ascii-magic.com/ascii/ascii.js"></script>

<a href="/references/" class="art-link" title="See where this art comes from :)"><ascii-art id="random-art"></ascii-art></a>

<script eleventy:ignore>
	(function () {
		// Add or remove options here. Each one can have its own look and size.
		var choices = [
			{ piece: "fern-fractal", look: "squares", size: "8" },
			{ piece: "redwood-forest-light", look: "binary", size: "5" },
			{ piece: "northern-lights", look: "binary", size: "9" },
			{ piece: "campfire", look: "squares", size: "9" },
			{piece: "snowy-cabin", look: "binary", size: "9"}
		];

		var pick = choices[Math.floor(Math.random() * choices.length)];
		var art = document.getElementById("random-art");
		art.setAttribute("look", pick.look);
		art.setAttribute("size", pick.size);
		if (pick.speed) art.setAttribute("speed", pick.speed); // optional: 1 is normal, lower is slower
		art.setAttribute("piece", pick.piece);
	})();
</script>

# Hi there!

I am Benjamin Feldstein, and this section (and entire website) is still a work in progress :3

## *Mentions*

- [RIT Esports Officially Launches Gaming Scholarships](https://reporter.rit.edu/7534/news/rit-esports-officially-launches-gaming-scholarships/) — *Reporter Magazine*, September 2025
- [RIT to offer scholarships for successful esports program](https://spectrumlocalnews.com/nys/rochester/news/2025/05/02/rit-esports-scholarships-gaming) — *Spectrum News 1*, May 2025
- [RIT introduces esports scholarships](https://www.rit.edu/news/rit-introduces-esports-scholarships) — *RIT News*, February 2025
- [RIT Esports Continues Quest for Scholarships](https://reporter.rit.edu/6613/news/rit-esports-continues-quest-for-scholarships/) — *Reporter Magazine*, June 2024
- [RIT Esports wins national collegiate "Counter-Strike 2" championship](https://www.rit.edu/news/rit-esports-wins-national-collegiate-counter-strike-2-championship) — *RIT News*, December 2023
