<script>
   import { easingList }      from '#runtime/svelte/easing';
   import { slideFade }       from '#runtime/svelte/transition';

   /**
    * @import { TJSPosition } from '#runtime/svelte/store/position';
    */

   /**
    * @type {TJSPosition.Action.DraggableOptionsStore}
    */
   export let options;
</script>

<section transition:slideFade={{duration: 150}}>
   <hr>

   <div>
      <input type=checkbox bind:checked={options.tween}/>
      <span>Tween:</span>
      <!-- svelte-ignore a11y-missing-attribute -->
      <a on:click={() => options.resetTweenOptions()} data-tooltip="Reset Tween Options" role=presentation aria-label="Reset">
         <i class="fas fa-trash"></i>
      </a>
   </div>

   <div>
      <label>Duration:
         <input type=range min=0 max=3 step=0.01 bind:value={options.tweenDuration}>
         <input type=text bind:value={options.tweenDuration} readonly>
      </label>

      <label>Easing:
         <select bind:value={options.tweenEase}>
            {#each easingList as entry}
               <option value={entry}>{entry}</option>
            {/each}
         </select>
      </label>
   </div>
</section>

<style lang=scss>
   section {
      text-align: center;
      display: flex;
      flex-direction: column;
      gap: 0.5em;

      input[type=text] {
         max-width: 3.5em;
         pointer-events: none;
         text-align: center;
      }

      div {
         display: flex;
         align-items: center;
         gap: 0.75em;
      }

      label {
         display: flex;
         align-items: center;
         flex: 1;
         gap: 0.5em;
         text-align: right;
      }

      hr { width: 96% }
   }
</style>
