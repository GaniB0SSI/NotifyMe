<script>
    let title = $state();
    let text = $state();
 
    async function notify() {
 
        let permission = Notification.permission;
        if (permission !== "granted") {
            permission = await Notification.requestPermission();
        }
        if (permission === "granted") {
            new Notification("Hello from SvelteKit!", {
                body: " " +title + " " + text,

               
            });
        }
    }
</script>
<button onclick={notify}>Notify me!</button>
<label for="title">Title:</label>
<input id="title" type="text" bind:value={title} placeholder="Type something..." />
<label for="1">Text:</label>
<input id="1" type="text" bind:value={text} placeholder="Type something..." />
 