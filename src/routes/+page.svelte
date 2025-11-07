<script >
     let count = $state(1)
     const addcount = () =>{
		todos.push({item:I});
	        I = '';
     }
    let I = $state('');
    let todos = $state([
	     {
		     item:'Do thing'
	     }
     ]
     ) 	 
	import Rect from './rect.svelte';
</script>
<p>{count}{I}</p>
<input id="input" bind:value={I} />
<button onclick={addcount}/>
<ul>
{#each todos as todo,index}
	<li>{todo.item} {index} <button onclick={()=>todos.splice(index,1)} /></li>	
	<Rect/>
{/each}
</ul>

<Rect/>
<style>
	button {
		width:10%;
		transform: scaleY(2);
		height:10%;
		background-color:red;
	}			
</style>
