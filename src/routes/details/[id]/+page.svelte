<script lang="ts">
    import { page } from '$app/stores';
    import { onMount } from 'svelte';
    
    let item: { id: number; name: string; description: string } | null = null;
    let loading = true;
    let error = '';
    
    // Define interface for content items
    interface Content {
        id?: number;
        source_type?: string;
        food_id: number;
        orig_food_common_name?: string;
        orig_food_part?: string;
        orig_source_name?: string;
        orig_content?: number;
        orig_min?: number;
        orig_max?: number;
        orig_unit?: string;
    }
    
    let contents: Content[] = [];
    let contentsLoading = true;
    let contentsError = '';
    
    // Pagination variables for content table
    let currentContentPage = 1;
    const contentItemsPerPage = 10;
    let totalContentPages = 1;
    let displayedContents: Content[] = [];
    
    onMount(async () => {
        try {
            // Get the ID from the URL parameter
            const id = $page.params.id;
            
            // Use localStorage to retrieve the item details that were saved
            const storedItem = localStorage.getItem(`food_item_${id}`);
            
            if (storedItem) {
                item = JSON.parse(storedItem);
                loading = false;
                
                // After loading basic item details, fetch content data
                fetchContentData(item?.id ?? 0);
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
    
    async function fetchContentData(foodId: number) {
        contentsLoading = true;
        contentsError = '';
        
        try {
            const response = await fetch(`http://localhost:3000/api/contents/food/${foodId}`);
            
            if (!response.ok) {
                throw new Error(`API request failed with status ${response.status}`);
            }
            
            const result = await response.json();
            contents = result.data || [];
            
            // Reset pagination to first page when new data is loaded
            currentContentPage = 1;
            updateDisplayedContents();
        } catch (err) {
            console.error('Error fetching content data:', err);
            contentsError = 'Failed to load nutritional content data';
            contents = [];
        } finally {
            contentsLoading = false;
        }
    }
    
    function goBack() {
        history.back();
    }
    
    // Helper function to format numbers for display with 2 decimal places
    function formatNumber(value: number | undefined): string {
        if (value === undefined || value === null) return 'N/A';
        return Math.round(value*100) / 100 + '';
    }
    
    // Functions to handle content table pagination
    function updateDisplayedContents() {
        totalContentPages = Math.ceil(contents.length / contentItemsPerPage);
        displayedContents = contents.slice(
            (currentContentPage - 1) * contentItemsPerPage,
            currentContentPage * contentItemsPerPage
        );
    }
    
    function nextContentPage() {
        if (currentContentPage < totalContentPages) {
            currentContentPage++;
            updateDisplayedContents();
        }
    }
    
    function previousContentPage() {
        if (currentContentPage > 1) {
            currentContentPage--;
            updateDisplayedContents();
        }
    }
    
    // Update displayed contents whenever contents array or current page changes
    $: {
        if (contents) {
            updateDisplayedContents();
        }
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
            <h2>Description:</h2>
            <div class="description">
                {item.description}
            </div>
            
            <h2>Nutritional Content:</h2>
            
            {#if contentsLoading}
                <div class="loading">Loading nutritional content data...</div>
            {:else if contentsError}
                <div class="error-message">{contentsError}</div>
            {:else if contents.length === 0}
                <div class="no-data">No nutritional content data available for this item.</div>
            {:else}
                <div class="table-container">
                    <table class="content-table">
                        <thead>
                            <tr>
                                <th>Food Part</th>
                                <th>Source Name</th>
                                <th>Average</th>
                                <th>Min</th>
                                <th>Max</th>
                                <th>Unit</th>
                            </tr>
                        </thead>
                        <tbody>
                            {#each displayedContents as content}
                                <tr>
                                    <td>{content.orig_food_part || 'N/A'}</td>
                                    <td>{content.orig_source_name || 'N/A'}</td>
                                    <td>{formatNumber(content.orig_content)}</td>
                                    <td>{formatNumber(content.orig_min)}</td>
                                    <td>{formatNumber(content.orig_max)}</td>
                                    <td>{content.orig_unit || 'N/A'}</td>
                                </tr>
                            {/each}
                        </tbody>
                    </table>
                    
                    <!-- Pagination controls for content table -->
                    {#if contents.length > contentItemsPerPage}
                        <div class="pagination">
                            <button 
                                class="page-button" 
                                on:click={previousContentPage} 
                                disabled={currentContentPage === 1}
                            >
                                Previous
                            </button>
                            <span>Page {currentContentPage} of {totalContentPages}</span>
                            <button 
                                class="page-button" 
                                on:click={nextContentPage} 
                                disabled={currentContentPage === totalContentPages}
                            >
                                Next
                            </button>
                        </div>
                    {/if}
                </div>
            {/if}
        </div>
    {/if}
</div>

<style>
    :global(*) {
        font-family: Arial, sans-serif;
    }
    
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
        margin: 30px 0 15px 0;
    }
    
    .description {
        line-height: 1.6;
        white-space: pre-wrap;
        margin-bottom: 20px;
    }
    
    .error-message {
        color: red;
        text-align: center;
        margin: 20px 0;
    }
    
    .no-data {
        text-align: center;
        font-style: italic;
        color: #666;
        margin: 20px 0;
    }
    
    .table-container {
        overflow-x: auto;
        margin: 20px 0;
    }
    
    .content-table {
        width: 100%;
        border-collapse: collapse;
        min-width: 600px;
    }
    
    .content-table th, .content-table td {
        padding: 10px;
        text-align: left;
        border-bottom: 1px solid #ddd;
    }
    
    .content-table th {
        background-color: #f5f5f5;
        font-weight: bold;
        position: sticky;
        top: 0;
    }
    
    .content-table tr:hover {
        background-color: #f9f9f9;
    }
    
    .pagination {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 20px;
        margin-top: 20px;
    }
    
    .page-button {
        padding: 6px 12px;
        background-color: #4a9eff;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
    }
    
    .page-button:disabled {
        background-color: #cccccc;
        cursor: not-allowed;
    }
    
    .page-button:not(:disabled):hover {
        background-color: #357abd;
    }
</style>