<script lang="ts">
    import { ComparisonPageV2, type CompareSlugLoadData } from '@humanspeak/docs-kit'
    import { competitors, ours } from '#lib/compare-data.js'

    const exampleLinks: Record<string, { href: string; label: string }> = {
        'vs-jsdiff': { href: '/examples/word-diff', label: 'word diff example' },
        'vs-diff-match-patch': { href: '/examples/cleanup-modes', label: 'cleanup modes example' },
        'vs-diff2html': { href: '/examples/code-diff', label: 'code diff example' }
    }

    const { data }: { data: CompareSlugLoadData } = $props()
    const others = $derived(competitors.filter((competitor) => competitor.slug !== data.competitor.slug))
    const example = $derived(exampleLinks[data.competitor.slug])
</script>

<ComparisonPageV2
    competitor={data.competitor}
    {others}
    {ours}
    getStartedHref="/docs/getting-started"
    examplesHref={example?.href}
    examplesLabel={example?.label}
/>
