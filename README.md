**GitHub Page:** [View the Artwork](https://rhulofthumb.github.io/MA1800-web-art)

## Project Description

**NULL™ - A Pharmaceutical Solution to the Internet**

NULL is a interactive work exploring the psychological, emotional and behavioural consequences of contemporary internet culture. The project sets out to examine our increasingly dependent relationship with digital environments, questioning how commercial interests, social validation, constant connectivity, excessive information and the commodification of personal data influence our behaviour and relationships.

I set the work in a speculative dystopien future in the year 2041, the artwork introduces a fictional pharmaceutical product called NULL. Its developed by a corporation known as DEPENDENCE GROUP. This pill is presented as a pharmaceutical solution to the internet, its promises are to free individuals from their dependence on digital environments by altering their initial reaction and response to them. The core idea is to establish a central contradiction: rather than addressing the systems responsible for creating the dependency, the proposed solution will seek to change the individual. In this case the same commercial structures that profit from our dependence will now attempt to profit from our desire to escape it.

My artwork takes the form of an interconnected digital environment comprising of five installations/digital exhibitions:

- **The Advertising District** - This explores the commercialisation of attention, desire and identity.
- **The Validation Economy** - This examines the relationship between engagement by numbers, social comparison and self worth.
- **The Notification Fields** - This investigates our constant connectivity, anticipation coupled with overthinking nad the factors of emotional dependency and loneliness.
- **The Content Abyss** - This explores information overload, compulsive consumption and how we consume so much content that most of it's significance is low or none.
- **The Data Vault** - This examines the surveillance companies have over our digital identities, how compabies are able to predict our behaviours through this data and explores how large businesses reduce human identity to commercial value.

These installations are all connected through a central pharmaceutical narrative. I have created a fictional world where the audience will encounter exaggerated, but recognisable characteristics of contemporary internet.

My project seeks to communicate these characteristics through a direct experience. The audience will navigate the artwork through hyperlinks as well as the participation in interactions/installations that reproduce familiar patterns of digital behaviour. Repetition, anticipation, frustration, curiosity, comparison and overstimulation are used as artistic materials. My aim is that this encourages visitors to recognise aspects of their own online experiences within the work.

I use the browser itself as both the medium and the subject of the artwork. By using the very environment I am critiquing NULL uses visual language and interaction patterns as well as persuasive mechanisms common on the internet to expose their underlying problems and implications. HTML and CSS will be used not only as technical tools, but as creative materials as well.

The experience ultimately ends in the administration of the fictional pharmaceutical product. Once this pill is "consumed" it results in the gradual disappearance of the digital environment that has been worked through. The transition from an overwhelming stimulation to complete peace serves as my conclusion to the artwork. I question what remains when the systems that compete for our attention are removed. 

Through the combination of storytelling, corporate satire and interactive installation, the project questions not only why we find it difficult to disconnect, but who ultimately benefits from our inability to do so.

## Seminar Case Studies and Net Art Influences

The conceptual and technical direction of NULL draws inspiration from works of net art that challenge conventional web design, explore the relationship between individuals and digital systems, and use the internet as both an artistic medium and a subject of criticism.

### Olia Lialina — [My Boyfriend Came Back from the War](http://www.teleportacia.org/war/) (1996)

Lialina uses hyperlinks, fragmented browser frames and non linear storytelling to create an experience shaped by the whatever decisions the audience makes. This inspired the navigational structure of NULL, where I have used hyperlinks for artistic and narrative purposes rather than simple navigation tools. My audience will be able to construct their own experience through exploration & discovery.

### JODI — [wwwwwwwww.jodi.org](https://wwwwwwwww.jodi.org/)

JODI challenges conventional expectations of websites through visual disruption, unconventional interfaces and deliberately disorientating compositions. Their approach influenced the experimental visual language of NULL. Rather than using a traditional page structure, I have designed and implemented a "infinite canvas" (not really infinite) that jumps between compositions, simulating the distractions we experience and how easily our attention is lost. I found their use of overwhelming information, and unfamiliar interactions particularly inspiring. Rather than prioritising conventional web design practices, my artwork will use moments of confusion and disorientation to communicate its intentions.

### Heath Bunting — [ReadMe: Own, Be Owned or Remain Invisible](https://www.irational.org/_readme.html) (1998)

Bunting transforms a written article into a network of hyperlinks connecting individual words to corresponding commercial domain names. The work questions ownership and the identity of the internet. This inspired NULL's exploration of how digital systems transform human attention and turn human behaviour and identity into commercial assets.

### UBERMORGEN — [Vote-Auction](https://vote-auction.net/) (2000)

Vote Auction presents a online marketplace that individuals are able to sell their political votes. Its take on corporate language and commercial structures aims to exposes certain ethical issues when it comes to commodification. This approach directly inspires the fictional pharmaceutical narrative of NULL, I use a convincing corporate identity and combine that with a speculative commercial product to question the systems that profit from digital dependency.

## Technical Research

As the artwork will be developed entirely using HTML and CSS and without JavaScript, I had to refresh and extend my existing knowledge of CSS to achieve some of the more complex interactions and visual experiences.

### 1. Creating a Seemingly Infinite Canvas

I used the CSS `:target` pseudo class, custom properties and transformations to create a large, interconnected canvas rather than a conventional page structure. By assigning individual compositions horizontal and vertical coordinates, I use hyperlinks to reposition the canvas within a fixed viewport. This will allow the audience to move between artworks without traditional page navigation or JavaScript.

**Research:** [MDN — Using the :target pseudo-class in selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors/Using_%3Atarget)

### 2. Creating Conditional Interactions Without JavaScript

I revisited CSS pseudo classes, particularly `:checked` and `:has()`, to understand how native HTML input elements can retain interaction states and influence other elements within the document. This was particularly important when developing the progressive interactions and ensuring that the pharmaceutical product only becomes available once the audience has interacted with at least a part of all five installations.

**Research:** [Chrome for Developers — Child State Based Styling](https://developer.chrome.com/docs/modern-web-guidance/guides/css/child-state-based-styling)

### 3. Sequencing Complex CSS Animations

I refreshed my understanding of `@keyframes`, animation delays, timing functions and multiple simultaneous CSS animations. This research was particularly important for developing the concluding erasure sequence. It requried the coordinated movement of the pharmaceutical capsule, a cinematic zoom out of the entire canvas and the gradual disappearance of each installation. These events form one continuous and precisely timed experience without relying on JavaScript.

**Research:** [MDN — Using CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Animations/Using)

## Further Development

Future development of NULL could involve expanding the digital environment to explore even more modern day concerns perhaps this would include artificial intelligence and algorithmic manipulation.

An audience test could also inform refinements to the navigation, interactions and emotional impact of the artwork. If I were to take this outside of the browser, the project could be adapted into an immersive physical gallery installation. I could explore how scale, sound and spatial presentation might strengthen its concept whilst retaining its identity and roots to the digital space it was created in.

## Assets, Credits & Influences

### Created by me

-HTML & CSS Code
-Page Design & Layout
-Written Copy & Narative
-Artwork Concept

### Image Assets

My artowrk utilises a selection of existing photographic assets, which I have adapted through cropping, colour grading and image manipulation to establish a unique visual identity for each installation.

| Asset | Original source and creator | Licence |
|---|---|---|
| `relevance.jpg` | [Close-up of Blank Soda Cans](https://www.pexels.com/photo/close-up-of-blank-soda-cans-9462390/) — Lesya Terekhova, Pexels | [Pexels Licence](https://www.pexels.com/license/) |
| `belong.jpg` | [Close-Up Photo of Perfume Bottle](https://www.pexels.com/photo/close-up-photo-of-perfume-bottle-1653085/) — Diana, Pexels | [Pexels Licence](https://www.pexels.com/license/) |
| `self.jpg` | [Mannequin Oxford St Window](https://commons.wikimedia.org/wiki/File:Mannequin_oxford_st_window_(Unsplash).jpg) — Clem Onojeghuo, Wikimedia Commons | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| `validation-01.jpg` to `validation-12.jpg` | [Arrangement of 12 Female Mannequin Heads, Each with Distinct Physiognomy and Period Hair Style](https://www.metmuseum.org/art/collection/search/265295) — Dr Peter Weller, 1930s, The Metropolitan Museum of Art | [CC0 1.0](https://commons.wikimedia.org/wiki/File:-Arrangement_of_12_Female_Mannequin_Heads,_Each_with_Distinct_Physiognomy_and_Period_Hair_Style-_MET_DP106354.jpg) |
| `barcode-scanner.png` | [ESYPOS Barcode Scanner](https://commons.wikimedia.org/wiki/File:ESYPOS_Barcode_Scanner.jpg) — Deepakesy, Wikimedia Commons | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `capsule.png` | [A Capsule on a Green Surface](https://www.pexels.com/photo/a-capsule-on-a-green-surface-7615557/) — Nataliya Vaitkevich, Pexels | [Pexels Licence](https://www.pexels.com/license/) |
| `intervention-neurons.jpg` | [GFP Neurons](https://commons.wikimedia.org/wiki/File:GFP_Neurons.png) — Manuel Schottdorf, Wikimedia Commons | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `abyss-tv-static.jpg` | [Bildempfangsstörung Analoges Fernsehen (Analogue Television Reception Interference)](https://commons.wikimedia.org/wiki/File:Bildempfangsst%C3%B6rung_Analoges_Fernsehen.JPG) — Paulae, Wikimedia Commons | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

The twelve individual portraits within the Validation Economy are made from a single photographic work by Dr Peter Weller, listed above.

### Typography

The artwork utilises four open source typeface families from Google Fonts. I have stored each locally within the project files to remove the requirement for external font requests.

| Typeface | Intended application | Source |
|---|---|---|
| Archivo | Pharmaceutical branding, advertising headlines, counters and interface typography. | [Google Fonts — Archivo](https://fonts.google.com/specimen/Archivo) |
| Playfair Display | Luxury advertising, personal disclosures, editorial typography and the concluding message. | [Google Fonts — Playfair Display](https://fonts.google.com/specimen/Playfair+Display) |
| Fira Code | Technical interfaces, numerical data, timestamps and machine-readable information. | [Google Fonts — Fira Code](https://fonts.google.com/specimen/Fira+Code) |
| Noto Sans Symbols 2 | Heart symbols within the Validation Economy. | [Google Fonts — Noto Sans Symbols 2](https://fonts.google.com/specimen/Noto+Sans+Symbols+2) |

### Wider Visual and Cultural Influences

Beyond the practices of net art, NULL takes inspiration from a range of contemporary visual and cultural references.

- **Pharmaceutical advertising and corporate branding** - The clinical minimalism and reassuring language associated with pharmaceutical advertising and advertising in general inspired the fictional identity of NULL.
- **Social media and digital interface design** - I used familiar notification systems, engagement metrics, advertising formats and messaging interfaces. I have exaggerated them to expose their influence on human behaviour.
- **Dystopian and speculative fiction** - The artwork looks at themes of corporate power, technological dependency and individual autonomy, and in particular the unsettling relationship between technological progress and human wellbeing.
- **Surveillance capitalism and the attention economy** - Modern day concerns surrounding behavioural manipulation, personal data collection and the commercialisation of attention forms a foundation to the conceptual direction of the artwork.
- **Digital maximalism and minimalism** - The contrast between overwhelming visual stimulation and controlled, minimalist pharmaceutical compositions.

These influences helped me to establish a fictional environment that feels simultaneously familiar and unsettling, I have exaggerated existing cultural conditions rather than imagining something completely new and unfamiliar.
