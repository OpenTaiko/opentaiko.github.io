<script>
    // A score's grade: a tile in the colours of the game's grade art, the letter outlined in a deeper shade.
    import { gradeStyle, gradeInk } from "../lib/skin.js";

    export let grade = 'E';
    export let size = 30;

    // Ω drawn as a shape: fonts without Greek fall back to a wrong glyph
    const OMEGA = 'M4.5 19.5H9v-1.9C6.4 16.3 5 13.8 5 11c0-4 3-6.8 7-6.8S19 7 19 11c0 2.8-1.4 5.3-4 6.6v1.9h4.5';
</script>

<span
    class="grade"
    style="{gradeStyle(grade)}; width:{size}px; height:{size}px; font-size:{Math.round(size * 0.57)}px"
    title="Grade {grade}"
>{#if grade === 'Ω'}<svg viewBox="0 0 24 24" width={Math.round(size * 0.66)} height={Math.round(size * 0.66)} aria-label="Ω">
    <path d={OMEGA} stroke={gradeInk(grade)} stroke-width="6" transform="translate(0 1)" />
    <path d={OMEGA} stroke={gradeInk(grade)} stroke-width="6" />
    <path d={OMEGA} stroke="#ffffff" stroke-width="2.6" />
</svg>{:else}{grade}{/if}</span>

<style>
    .grade {
        flex: none;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        border-radius: 9px;
        border: 2px solid var(--ink);
        color: #ffffff;
        font-weight: 500;
        line-height: 1;
        box-shadow: 0 2px 0 rgba(13, 36, 64, 0.25);
    }
    svg {
        display: block;
        overflow: visible;
    }
    path {
        fill: none;
        stroke-linecap: round;
        stroke-linejoin: round;
    }
</style>
