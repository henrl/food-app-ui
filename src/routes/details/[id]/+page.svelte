<script lang="ts">
    import { page } from '$app/stores';
    import { onMount } from 'svelte';
    
    let item: { id: number; name: string; description: string } | null = null;
    let loading = true;
    let error = '';
    
    onMount(async () => {
        try {
            // Get the ID from the URL parameter
            const id = $page.params.id;
            
            // Use localStorage to retrieve the item details that were saved
            const storedItem = localStorage.getItem(`food_item_${id}`);
            
            if (storedItem) {
                item = JSON.parse(storedItem);
                loading = false;
            } else {
                error = 'Item details not found';
                loading = false;
            }
        } catch (err) {
            console.error('Error loading item details:', err);
            error = 'Failed to load item details';
            loading = false;
        }
    });
    
    function goBack() {
        history.back();
    }
</script>

<svelte:head>
    <title>{item ? `${item.name} Details` : 'Item Details'}</title>
</svelte:head>

<div class="details-container">
    <button class="back-button" on:click={goBack}>← Back to Search</button>
    
    {#if loading}
        <div class="loading">Loading item details...</div>
    {:else if error}
        <div class="error-message">{error}</div>
    {:else if item}
        <div class="item-details">
            <h1>{item.name}</h1>
            <div class="item-id">ID: {item.id}</div>
            <h2>Description:</h2>
            <div class="description">
                {item.description}
            </div>
        </div>
    {/if}
</div>

<style>
    .details-container {
        max-width: 800px;
        margin: 20px auto;
        padding: 20px;
    }
    
    .back-button {
        padding: 8px 16px;
        background-color: #4a9eff;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        margin-bottom: 20px;
    }
    
    .back-button:hover {
        background-color: #357abd;
    }
    
    .loading {
        text-align: center;
        font-style: italic;
        margin: 40px 0;
    }
    
    .item-details h1 {
        font-size: 24px;
        margin-bottom: 10px;
    }
    
    .item-id {
        color: #666;
        font-size: 14px;
        margin-bottom: 20px;
    }
    
    h2 {
        font-size: 18px;
        margin-bottom: 10px;
    }
    
    .description {
        line-height: 1.6;
        white-space: pre-wrap;
    }
    
    .error-message {
        color: red;
        text-align: center;
        margin: 40px 0;
    }
</style>