<script setup lang="ts" vapor>
interface Point {
  title: string;
  detail: string;
}

interface Tool {
  name: string
  hue: number
  icon: string
  solid?: boolean
  box?: string
  rule?: 'evenodd'
}

interface ToolGroup {
  area: string
  hue: number
  tools: Tool[]
}

const schools: Point[] = [
  {
    title: "Technical University Sofia",
    detail: "Bachelor's and Master's in Informatics and Computer Science",
  },
  { title: 'Language High School "Bertolt Brecht"', detail: "English and German profile" },
];

const jobs = [
  { company: "Get it Done Technologies GmbH", stack: "NestJS, Vue.js and TypeScript", months: 1 },
  { company: "Softaware", stack: "NestJS, Nuxt and TypeScript", months: 6 },
];

// Pasted icons. ASP.NET and Docker: Simple Icons. C# and Linux: Griddy Icons. Vue: Catppuccin.
// Their license links: github.com/simple-icons/simple-icons, github.com/griddy-icons/griddy-icons,
// github.com/catppuccin/vscode-icons
const marks = {
  dotnet:
    "M24 8.77h-2.468v7.565h-1.425V8.77h-2.462V7.53H24zm-6.852 7.565h-4.821V7.53h4.63v1.24h-3.205v2.494h2.953v1.234h-2.953v2.604h3.396zm-6.708 0H8.882L4.78 9.863a3 3 0 0 1-.258-.51h-.036q.048.283.048 1.21v5.772H3.157V7.53h1.659l3.965 6.32q.25.392.323.54h.024q-.06-.35-.06-1.185V7.529h1.372zm-8.703-.693a.868.829 0 0 1-.869.829a.868.829 0 0 1-.868-.83a.868.829 0 0 1 .868-.828a.868.829 0 0 1 .869.829",
  csharp:
    "m20.925 6.905l.05-.035a1.13 1.13 0 0 0-.4-.435L12.52 1.8c-.135-.085-.315-.115-.515-.115s-.385.05-.515.115L3.485 6.455C3.2 6.62 3 7.04 3 7.355v9.29c0 .185.035.385.15.565l-.035.015c.085.135.2.25.315.315l8.04 4.655c.135.085.315.115.515.115s.385-.05.515-.115l8.005-4.655c.285-.165.485-.585.485-.9v-9.3a.85.85 0 0 0-.065-.435m-8.92 11.675a6.587 6.587 0 0 1-6.585-6.585a6.587 6.587 0 0 1 6.585-6.585c2.45 0 4.585 1.35 5.72 3.335l-2.17 1.25a4.07 4.07 0 0 0-3.55-2.085a4.093 4.093 0 0 0-4.085 4.085a4.093 4.093 0 0 0 4.085 4.085a4.08 4.08 0 0 0 3.55-2.07l2.15 1.265a6.59 6.59 0 0 1-5.705 3.3zm8.505-6.92h-.535l-.15.665h.685v.835h-.835l-.2 1h-.815l.2-1h-.635l-.2 1h-.8l.2-1h-.415v-.835h.585l.15-.665h-.735v-.835h.885l.2-1h.815l-.2 1h.635l.2-1h.8l-.2 1h.365zm-2.12.665h.635l.15-.665h-.635z",
  vue: "M1 1.5h5.44L8 4.56L9.56 1.5H15l-6.99 13zM12.05 1.73L8 9.28L3.95 1.73",
  docker:
    "M20.5 5A2.5 2.5 0 0 0 18 7.5A2.5 2.5 0 0 0 15.5 5H12v2a3 3 0 0 0 3 3h1.5v1.5H15A4.5 4.5 0 0 1 10.5 7V5H4a4 4 0 0 0-4 4v6a4 4 0 0 0 4 4h11a4 4 0 0 0 4-4v-5h2a3 3 0 0 0 3-3V5Z",
  linux:
    "M20.542 19.409c-.323-.267-.654-.526-.956-.815c-.336-.322-.548-.71-.502-1.202c.026-.284-.039-.527-.38-.622c.08-.208.155-.347.186-.495c.034-.166.032-.34.036-.51c.048-1.794-.6-3.366-1.56-4.832a55 55 0 0 0-1.373-1.992c-.737-1.024-1.001-2.175-1.015-3.417a8.6 8.6 0 0 0-.194-1.706c-.237-1.088-.82-1.938-1.876-2.394a3.76 3.76 0 0 0-2.502-.195c-1.243.325-1.994 1.248-1.98 2.536c.013 1.24.075 2.48.166 3.718c.052.7-.056 1.305-.521 1.861a19 19 0 0 0-1.235 1.692a5 5 0 0 0-.554 1.068c-.373 1.02-.715 2.047-1.31 2.97c-.22.342-.245.725-.089 1.116c.04.102.065.258.016.339c-.424.703-.902 1.322-1.812 1.457c-.716.107-.751.237-.73.975c.019.6.012 1.207-.05 1.804c-.065.64.002.814.62.967c1.426.355 2.865.657 4.23 1.234c.58.246 1.163.16 1.631-.317c.489-.499 1.106-.694 1.772-.695c1.132 0 2.264.054 3.396.067c.306.003.482.117.605.395c.152.341.407.592.8.635c.756.083 1.443-.029 2.015-.604a7.5 7.5 0 0 1 2.451-1.662c.267-.111.519-.286.74-.476c.4-.346.38-.567-.025-.9M11.289 4.92c.136-.468.456-.772.944-.864c.41-.077.756.124 1.015.584c.278.497.37 1.016.132 1.56c-.195.445-.287.486-.742.335c-.086-.028-.17-.061-.32-.117c.127-.107.207-.186.3-.249c.203-.139.26-.334.242-.567c-.025-.304-.265-.575-.511-.571c-.22.003-.407.21-.432.525c-.016.196.017.396.03.646c-.62-.184-.847-.635-.658-1.282m-2.296-.405c.23-.347.576-.417.918-.184c.366.247.64.946.498 1.364c-.051.152-.203.27-.309.403l-.109-.067c-.041-.226-.05-.466-.136-.672c-.055-.131-.226-.213-.346-.317c-.112.133-.304.26-.316.4c-.016.196.086.411.175.6c.056.12.18.206.308.345l-.346.272c-.543-.486-.705-1.588-.337-2.144m6.78 11.56c-.036.468-.09.488-.56.557c-.335.049-.425.136-.442.534a18 18 0 0 0-.002 1.395c.01.32-.097.569-.316.791c-1.218 1.235-2.673 1.82-4.413 1.607c-.75-.091-1.242-.548-1.638-1.195c.177-.065.307-.11.434-.16c.562-.23.668-.713.219-1.131c-.34-.316-.718-.591-1.082-.88c-.352-.28-.708-.555-1.06-.834c-.3-.238-.415-.545-.423-.934a6 6 0 0 1 .565-2.655c.348-.758.618-1.551.944-2.32c.168-.396.343-.802.59-1.15c.237-.334.384-.66.358-1.07c-.015-.229-.003-.46-.003-.691l.127-.063c.206.177.415.35.616.532c.729.657 1.421.687 2.218.12c.34-.24.708-.444 1.067-.657c.09-.052.197-.076.348-.132l1.148 2.7c.193.454.348.93.588 1.359c.48.86.737 1.766.733 2.75c-.003.509.024 1.02-.015 1.526Z",
};

// hue sets the hover color, icon is an SVG path on a 24x24 grid
const stack: ToolGroup[] = [
  {
    area: "Backend",
    hue: 300,
    tools: [
      { name: "C#", hue: 300, icon: marks.csharp, solid: true },
      { name: "ASP.NET", hue: 265, icon: marks.dotnet, solid: true },
      { name: "EF Core", hue: 330, icon: "M4 8h15l-4-4M20 16H5l4 4" },
    ],
  },
  {
    area: "Frontend",
    hue: 10,
    tools: [
      { name: "TypeScript / JavaScript", hue: 250, icon: "m8 7-5 5 5 5M16 7l5 5-5 5" },
      { name: "VueJS", hue: 155, icon: marks.vue, solid: false, box: "0 0 16 16" },
      { name: "HTML / CSS", hue: 40, icon: "M3 5h18v14H3zM3 9h18" },
    ],
  },
  {
    area: "Data and infrastructure",
    hue: 230,
    tools: [
      {
        name: "PostgreSQL",
        hue: 250,
        icon: "M4 6c0-4 16-4 16 0S4 10 4 6v12c0 4 16 4 16 0V6M4 12c0 4 16 4 16 0",
      },
      { name: "Docker", hue: 220, icon: marks.docker, solid: true },
    ],
  },
  {
    area: "Operating systems",
    hue: 85,
    tools: [{ name: "Linux", hue: 85, icon: marks.linux, solid: true, rule: "evenodd" }],
  },
];

const github = "https://github.com/SpasMilenkov";

const projects = [
  {
    name: "Alexandria",
    slug: "Project-Alexandria",
    colors: { "--bg": "#f4eeda", "--fg": "#123328", "--accent": "#047857" },
    text: "A self-hosted alternative to Google Drive, Google Photos and Spotify that stores, categorizes and works with large amounts of data on minimal hardware. Currently deployed and serving 3 households.",
  },
  {
    name: "Document Classification Algorithm",
    slug: "Document-Classification-Algorithm",
    colors: { "--bg": "#dde5f6", "--fg": "#17233f", "--accent": "#33509e" },
    text: "A university project that classifies documents using OpenMPI in C++. It ran on a cluster of machines on the Grid5000 infrastructure.",
  },
  {
    name: "HTML Crawler",
    slug: "HTML-Crawler",
    colors: { "--bg": "#d6d6d9", "--fg": "#232326", "--accent": "#55555e" },
    text: "A university project that parses primitive HTML in C# without system libraries and renders it in a Windows Forms application.",
  },
  {
    name: "InvenTU",
    slug: "invenTU",
    colors: { "--bg": "#262624", "--fg": "#f3f1ea", "--accent": "#d97757" },
    text: "A university project serving as an inventory management system.",
  },
  {
    name: "VGL",
    slug: "VGL",
    colors: { "--bg": "#ff7a1a", "--fg": "#1e1e21", "--accent": "#1e1e21" },
    text: "A university project: a personalized forum and game library for users connected to their Steam profiles, written in Java and Astro.",
  },
];

// 5x7 pixel font: each string is a row, 1 is a lit square
const font: Record<string, string> = {
  C: "01110 10001 10000 10000 10000 10001 01110",
  D: "11110 10001 10001 10001 10001 10001 11110",
  J: "00111 00010 00010 00010 00010 10010 01100",
  R: "11110 10001 10001 11110 10100 10010 10001",
  T: "11111 00100 00100 00100 00100 00100 00100",
  U: "10001 10001 10001 10001 10001 10001 01110",
  W: "10001 10001 10001 10101 10101 11011 10001",
  S: "01111 10000 10000 01110 00001 00001 11110",
  P: "11110 10001 10001 11110 10000 10000 10000",
  A: "01110 10001 10001 11111 10001 10001 10001",
  M: "10001 11011 10101 10101 10001 10001 10001",
  I: "11111 00100 00100 00100 00100 00100 11111",
  L: "10000 10000 10000 10000 10000 10000 11111",
  E: "11111 10000 10000 11110 10000 10000 11111",
  N: "10001 11001 10101 10101 10011 10001 10001",
  K: "10001 10010 10100 11000 10100 10010 10001",
  O: "01110 10001 10001 10001 10001 10001 01110",
  V: "10001 10001 10001 10001 10001 01010 00100",
};

const digits = [
  "01110 10001 10011 10101 11001 10001 01110",
  "00100 01100 00100 00100 00100 00100 01110",
  "01110 10001 00001 00010 00100 01000 11111",
  "11110 00001 00001 01110 00001 00001 11110",
  "00010 00110 01010 10010 11111 00010 00010",
  "11111 10000 11110 00001 00001 10001 01110",
  "00110 01000 10000 11110 10001 10001 01110",
  "11111 00001 00010 00100 01000 01000 01000",
  "01110 10001 10001 01110 10001 10001 01110",
  "01110 10001 10001 01111 00001 00010 01100",
];
digits.forEach((rows, digit) => (font[digit] = rows));

// Lit squares of a number, for the job durations
function numberCells(value: number | string) {
  const letters = [...String(value)].map((d) => font[d]!.split(" "));
  const rows = Array.from({ length: 7 }, (_, y) => letters.map((l) => l[y]).join("0"));
  const width = rows[0]!.length;
  const cells = Array.from({ length: width * 7 }, (_, i) => {
    const x = i % width;
    const y = Math.floor(i / width);
    return { x, y, lit: rows[y]![x] === "1" };
  });
  return { width, cells };
}

// One grid per word, with a one square margin around the letters
const words = ["SPAS", "MILENKOV"].map((word) => {
  const letters = [...word].map((letter) => font[letter]!.split(" "));
  const rows = Array.from({ length: 7 }, (_, y) => letters.map((l) => l[y]).join("0"));
  const width = rows[0]!.length + 2;
  const cells = Array.from({ length: width * 9 }, (_, i) => {
    const x = i % width;
    const y = Math.floor(i / width);
    const lit = rows[y - 1]?.[x - 1] === "1";
    return { x, y, lit, shade: lit ? 0.75 + ((x * 3 + y * 5) % 3) * 0.125 : 0.1 };
  });
  return { word, width, cells };
});

// Squares that grow denser towards the bottom right corner of a card
const tiles = Array.from({ length: 16 * 12 }, (_, i) => {
  const x = i % 16;
  const y = Math.floor(i / 16);
  const fade = ((x / 15 + y / 11) / 2) ** 3;
  return { x, y, opacity: fade * (0.3 + ((x * 7 + y * 13) % 5) * 0.1) };
});
</script>

<template>
  <div class="page">
    <header class="hero">
      <h1 class="visually-hidden">Spas Milenkov</h1>
      <div class="name" aria-hidden="true">
        <svg
          v-for="item in words"
          :key="item.word"
          :viewBox="`0 0 ${item.width} 9`"
          :style="{ '--cols': item.width }"
        >
          <rect
            v-for="cell in item.cells"
            :key="`${cell.x}-${cell.y}`"
            :x="cell.x + 0.08"
            :y="cell.y + 0.08"
            width="0.84"
            height="0.84"
            rx="0.2"
            :class="{ lit: cell.lit }"
            :opacity="cell.shade"
            :style="{
              animationDelay: `-${((cell.x * 37 + cell.y * 91) % 70) / 10}s`,
              animationDuration: `${4 + ((cell.x * 13 + cell.y * 29) % 30) / 10}s`,
            }"
          />
        </svg>
      </div>
      <p class="intro">
        Software developer who likes to build things end to end. Master's in Informatics and
        Computer Science from Technical University Sofia.
      </p>
      <a :href="github" target="_blank" rel="noopener">Find me on GitHub</a>
    </header>

    <section>
      <h2>Projects</h2>
      <div class="projects">
        <article v-for="project in projects" :key="project.slug" :style="project.colors">
          <svg
            class="tiles"
            viewBox="0 0 16 12"
            preserveAspectRatio="xMaxYMax slice"
            aria-hidden="true"
          >
            <rect
              v-for="tile in tiles"
              :key="`${tile.x}-${tile.y}`"
              :x="tile.x + 0.08"
              :y="tile.y + 0.08"
              width="0.84"
              height="0.84"
              rx="0.2"
              :opacity="tile.opacity"
            />
          </svg>
          <h3>{{ project.name }}</h3>
          <p>{{ project.text }}</p>
          <a :href="`${github}/${project.slug}`" target="_blank" rel="noopener">
            {{ project.name }} source
          </a>
        </article>
      </div>
    </section>

    <section>
      <h2>Work</h2>
      <ul class="jobs">
        <li v-for="job in jobs" :key="job.company">
          <p class="duration">
            <svg :viewBox="`0 0 ${numberCells(job.months).width} 7`" aria-hidden="true">
              <rect
                v-for="cell in numberCells(job.months).cells"
                :key="`${cell.x}-${cell.y}`"
                :x="cell.x + 0.08"
                :y="cell.y + 0.08"
                width="0.84"
                height="0.84"
                rx="0.2"
                :class="{ lit: cell.lit }"
              />
            </svg>
            <span class="visually-hidden">{{ job.months }}</span>
          </p>
          <div>
            <h3>{{ job.company }}</h3>
            <p>Full stack developer with {{ job.stack }}</p>
          </div>
        </li>
      </ul>
    </section>

    <section>
      <h2>Tools</h2>
      <div class="stack">
        <div v-for="group in stack" :key="group.area" :style="{ '--hue': group.hue }">
          <svg
            class="tiles"
            viewBox="0 0 16 12"
            preserveAspectRatio="xMaxYMax slice"
            aria-hidden="true"
          >
            <rect
              v-for="tile in tiles"
              :key="`${tile.x}-${tile.y}`"
              :x="tile.x + 0.08"
              :y="tile.y + 0.08"
              width="0.84"
              height="0.84"
              rx="0.2"
              :opacity="tile.opacity"
            />
          </svg>
          <h3>{{ group.area }}</h3>
          <ul>
            <li v-for="tool in group.tools" :key="tool.name" :style="{ '--hue': tool.hue }">
              <svg
                :viewBox="tool.box ?? '0 0 24 24'"
                :class="{ solid: tool.solid, small: tool.box }"
                aria-hidden="true"
              >
                <path :d="tool.icon" :fill-rule="tool.rule" />
              </svg>
              {{ tool.name }}
            </li>
          </ul>
        </div>
      </div>
    </section>

    <section>
      <h2>Studies</h2>
      <ul class="schools">
        <li v-for="school in schools" :key="school.title">
          <h3>{{ school.title }}</h3>
          <p>{{ school.detail }}</p>
        </li>
      </ul>
    </section>
  </div>
</template>

<style scoped>
.page {
  --accent: hsl(345deg 65% 42%);
  padding: 1rem clamp(0rem, 2vw, 2rem);
}

@media (prefers-color-scheme: dark) {
  .page {
    --accent: hsl(345deg 85% 70%);
  }
}

h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.1;
}

h2 {
  margin-bottom: 1.25rem;
}

h3 {
  font-size: 1.05rem;
}

section {
  margin-top: 3.5rem;
}

ol,
ul {
  list-style: none;
  padding: 0;
}

a {
  color: var(--accent);
  text-underline-offset: 0.2em;
}

a:hover {
  text-decoration-thickness: 3px;
}

h1,
h2,
h3 {
  font-weight: 400;
}

.stack {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr));
  gap: 2rem;
}

.stack > div {
  border-top: 2px solid var(--accent);
  padding-top: 0.75rem;
}

.stack li {
  font-size: clamp(1.5rem, 2.5vw, 2.25rem);
  font-weight: 300;
  line-height: 1.35;
}

.projects {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(22rem, 100%), 1fr));
  gap: 2.5rem;
}

.projects p {
  margin: 0.5rem 0;
}

.jobs li {
  display: grid;
  grid-template-columns: 11rem minmax(0, 1fr);
  gap: 2rem;
  align-items: center;
  padding: 1.25rem 0;
  border-top: 1px solid color-mix(in srgb, currentColor 18%, transparent);
}

.jobs h3 {
  font-size: 1.5rem;
}

@media (max-width: 48rem) {
  .jobs li {
    grid-template-columns: 1fr;
    gap: 0.75rem;
  }
}

/* Soft cards for experience and technology */
.jobs {
  display: grid;
  gap: 1rem;
}

.jobs li,
.stack > div {
  border: 0;
  border-radius: 20px;
  padding: 1.5rem;
  background: color-mix(in srgb, currentColor 6%, transparent);
}

.stack > div {
  background: oklch(65% 0.14 var(--hue) / 12%);
}

.stack li {
  --lightness: 48%;
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.stack li:hover {
  color: oklch(var(--lightness) 0.16 var(--hue));
}

.stack svg {
  flex: none;
  width: 1em;
  height: 1em;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
}

@media (prefers-color-scheme: dark) {
  .stack li {
    --lightness: 78%;
  }
}

@media (prefers-reduced-motion: no-preference) {
  .stack li {
    transition: color 0.25s ease;
  }
}

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.name {
  display: flex;
}

/* Both words share one square size */
.name svg {
  flex: var(--cols) 1 0;
  min-width: 0;
  height: auto;
  fill: currentColor;
}

.name .lit {
  fill: var(--accent);
}

.intro {
  max-width: 40ch;
  margin: 1.5rem 0 0.75rem;
  font-size: clamp(1.25rem, 2.2vw, 2rem);
  font-weight: 300;
}

@media (max-width: 48rem) {
  .name {
    display: block;
  }

  .name svg {
    width: calc(var(--cols) / 49 * 100%);
  }
}

/* Full height cover. 2rem accounts for the #app padding */
.hero {
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: calc(100svh - 2rem);
}

/* Each square dims on its own timing */
@media (prefers-reduced-motion: no-preference) {
  .name rect {
    animation: twinkle 6s ease-in-out infinite;
  }
}

@keyframes twinkle {
  50% {
    fill-opacity: 0.4;
  }
}

.stack > div {
  position: relative;
  isolation: isolate;
  overflow: hidden;
}

.stack svg.tiles {
  position: absolute;
  inset: 0;
  z-index: -1;
  width: 100%;
  height: 100%;
  fill: oklch(65% 0.16 var(--hue));
  stroke: none;
}

.duration svg {
  display: block;
  height: 5rem;
  margin-bottom: 0.5rem;
  fill: currentColor;
  fill-opacity: 0.08;
}

.duration .lit {
  fill: var(--accent);
  fill-opacity: 1;
}

/* Project cards, each in its own colors */
.projects {
  grid-template-columns: repeat(6, 1fr);
  gap: 1rem;
}

.projects article {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  grid-column: span 2;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  border: 0;
  border-radius: 20px;
  padding: 1.5rem;
  min-height: 15rem;
  background: var(--bg);
  color: var(--fg);
}

/* Two wide cards on the first row, three below */
.projects article:nth-child(-n + 2) {
  grid-column: span 3;
}

.projects h3 {
  font-size: 1.75rem;
  font-weight: 400;
}

.projects p {
  max-width: 55ch;
}

.projects a {
  margin-top: auto;
}

.projects .tiles {
  position: absolute;
  inset: 0;
  z-index: -1;
  width: 100%;
  height: 100%;
  fill: var(--accent);
  opacity: 0.45;
}

@media (max-width: 64rem) {
  .projects article,
  .projects article:nth-child(-n + 2) {
    grid-column: 1 / -1;
  }
}

/* Studies: quiet rows with a small accent square */
.schools li {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  column-gap: 0.75rem;
  padding: 0.75rem 0;
}

.schools li::before {
  content: "";
  width: 0.5rem;
  height: 0.5rem;
  margin-top: 0.5rem;
  border-radius: 2px;
  background: light-dark(oklch(55% 0.16 60), oklch(78% 0.14 60));
}

.schools p {
  grid-column: 2;
  opacity: 0.75;
}

h2 {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 2rem;
  font-weight: 300;
}

h2::before {
  content: "";
  width: 0.5em;
  height: 0.5em;
  border-radius: 0.12em;
  background: var(--accent);
}

.stack {
  grid-template-columns: repeat(4, 1fr);
}

.stack svg.solid {
  fill: currentColor;
  stroke: none;
}

.stack svg.small {
  stroke-width: 1;
}

@media (max-width: 70rem) {
  .stack {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 40rem) {
  .stack {
    grid-template-columns: 1fr;
  }
}

section:nth-of-type(1) { --hue: 345; }
section:nth-of-type(2) { --hue: 250; }
section:nth-of-type(3) { --hue: 155; }
section:nth-of-type(4) { --hue: 60; }

h2 {
  --mark: oklch(55% 0.16 var(--hue));
  position: relative;
  width: fit-content;
}

h2::before {
  background: var(--mark);
}

h2::after {
  content: '';
  position: absolute;
  inset: auto 0 -0.15em;
  height: 2px;
  background: var(--mark);
  transform: scaleX(0);
  transform-origin: left;
}

h2:hover {
  color: var(--mark);
}

h2:hover::after {
  transform: scaleX(1);
}

@media (prefers-color-scheme: dark) {
  h2 {
    --mark: oklch(78% 0.14 var(--hue));
  }
}

@media (prefers-reduced-motion: no-preference) {
  h2 {
    transition: color 0.25s ease;
  }

  h2::after {
    transition: transform 0.3s ease;
  }
}
</style>
