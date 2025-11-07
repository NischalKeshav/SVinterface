<script>
	let size = $state(50);
	let canvas;5
	let color = $state('#000000')
	$effect(()=>{
		const context = canvas.getContext('2d');
		context.clearRect(0,0,canvas.width,canvas.height);
		context.fillStyle = color;
		context.fillRect(0, 0, size, size);	
	}
	)
	const switchcolor = () => {
		if (color == '#000000'){
			color = '#ffffff';
		}
		else{
			color = '#ff0000'
		}
	}
</script>

<p>1Canvas</p>
<button onclick={()=>switchcolor()}/>
<canvas bind:this={canvas} width="100" height="100" />

