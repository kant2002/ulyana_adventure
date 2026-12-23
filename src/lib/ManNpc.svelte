<svelte:options
  customElement={{
    tag: 'man-npc',
    props: {
      x: { type: 'Number' },
      y: { type: 'Number' },
      tileSize: { attribute: 'tile-size', type: 'Number' },
    },
  }}
/>

<script lang="ts">
  import frame1 from '../../assets/sprites/characters/man/Main character1.png'
  import frame2 from '../../assets/sprites/characters/man/Main character2.png'
  import frame3 from '../../assets/sprites/characters/man/Main character3.png'
  import frame4 from '../../assets/sprites/characters/man/Main character4.png'

  interface Props {
    x?: number
    y?: number
    tileSize?: number
  }

  let {
    x = 0,
    y = 0,
    tileSize = 64,
  }: Props = $props()

  const frames = [frame1, frame2, frame3, frame4]
  let frame = $state(0)
  let normalizedTileSize = $derived(
    Number.isFinite(tileSize) && tileSize > 0 ? tileSize : 64,
  )

  $effect(() => {
    const timer = setInterval(() => {
      frame = (frame + 1) % frames.length
    }, 250)
    return () => clearInterval(timer)
  })
</script>

<img
  src={frames[frame]}
  alt="Мужчина"
  draggable="false"
  style:left={`${x * normalizedTileSize}px`}
  style:top={`${y * normalizedTileSize}px`}
  style:width={`${normalizedTileSize}px`}
  style:height={`${normalizedTileSize}px`}
/>

<style>
  :host {
    display: block;
  }

  img {
    position: absolute;
    display: block;
    object-fit: contain;
    image-rendering: pixelated;
    user-select: none;
  }
</style>
