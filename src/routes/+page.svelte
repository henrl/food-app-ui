<script lang="ts">
    import { goto } from '$app/navigation';

    let searchQuery = '';
    let searchResults: Array<{id: number, name: string, description: string | null}> = [];
    let currentPage = 1;
    const itemsPerPage = 5;
    let isLoading = false;
    let error = '';
    const maxDescriptionLength = 500;

    async function handleSearch() {
        if (!searchQuery.trim()) return;
        
        isLoading = true;
        error = '';
        
        try {
            const response = await fetch(`http://localhost:3000/api/foods/search?q=${encodeURIComponent(searchQuery.trim())}`);
            
            if (!response.ok) {
                throw new Error(`API request failed with status ${response.status}`);
            }
            
            const result = await response.json();
            searchResults = result.data || [];
            
            // Reset to first page when new search is performed
            currentPage = 1;
        } catch (err) {
            console.error('Error fetching search results:', err);
            error = 'Failed to fetch search results. Please try again.';
            searchResults = [];
        } finally {
            isLoading = false;
        }
    }

    function handleKeyPress(event: KeyboardEvent) {
        if (event.key === 'Enter') {
            handleSearch();
        }
    }

    // Helper function to truncate text
    function truncateText(text: string | null, maxLength: number): string {
        if (!text) return '';
        if (text.length <= maxLength) return text;
        return text.substring(0, maxLength) + '...';
    }

    $: totalPages = Math.ceil(searchResults.length / itemsPerPage);
    $: displayedResults = searchResults.slice(
        (currentPage - 1) * itemsPerPage,
        currentPage * itemsPerPage
    );

    function nextPage() {
        if (currentPage < totalPages) currentPage++;
    }

    function previousPage() {
        if (currentPage > 1) currentPage--;
    }

    function showDetails(item: {id: number, name: string, description: string | null}) {
        // Store the item details in localStorage for the details page to retrieve
        localStorage.setItem(`food_item_${item.id}`, JSON.stringify(item));
        
        // Navigate to the details page with the item ID as parameter
        goto(`/details/${item.id}`);
    }
</script>

<div class="search-container">
    <input 
        type="text" 
        bind:value={searchQuery}
        on:keypress={handleKeyPress}
        placeholder="Search a food item e.g. coffee" 
        class="search-input" 
    />
    <button 
        class="search-button" 
        on:click={handleSearch}
        disabled={!searchQuery.trim() || isLoading}
    >
        {isLoading ? 'Searching...' : 'Search'}
    </button>
</div>

{#if error}
    <div class="error-message">{error}</div>
{/if}

{#if searchResults.length > 0}
    <div class="results-container">
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Name</th>
                    <th>Description</th>
                    <th>Action</th>
                </tr>
            </thead>
            <tbody>
                {#each displayedResults as item}
                    <tr>
                        <td>{item.id}</td>
                        <td>{item.name}</td>
                        <td>
                            {truncateText(item.description, maxDescriptionLength)}
                            {#if item.description && item.description.length > maxDescriptionLength}
                                <span class="truncated-indicator" title="Click Details to see full description">...</span>
                            {/if}
                        </td>
                        <td>
                            <button class="details-button" on:click={() => showDetails(item)}>
                                Details
                            </button>
                        </td>
                    </tr>
                {/each}
            </tbody>
        </table>

        <div class="pagination">
            <button class="page-button" on:click={previousPage} disabled={currentPage === 1}>
                Previous
            </button>
            <span>Page {currentPage} of {totalPages}</span>
            <button class="page-button" on:click={nextPage} disabled={currentPage === totalPages}>
                Next
            </button>
        </div>
    </div>
{/if}

<style>
    :global(*) {
        font-family: Arial, sans-serif;
    }

    .search-container {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 10px;
        padding: 20px;
    }

    .search-input {
        padding: 8px 12px;
        border: 1px solid #ccc;
        border-radius: 4px;
        font-size: 16px;
        width: 300px;
    }

    .search-button {
        padding: 8px 16px;
        background-color: #4a9eff;
        color: white;
        border: none;
        border-radius: 4px;
        font-size: 16px;
        cursor: pointer;
    }

    .search-button:hover {
        background-color: #357abd;
    }

    .search-button:disabled {
        background-color: #cccccc;
        cursor: not-allowed;
    }

    .results-container {
        margin: 20px auto;
        max-width: 800px;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        margin-bottom: 20px;
    }

    th, td {
        padding: 12px;
        text-align: left;
        border-bottom: 1px solid #ddd;
    }

    th {
        background-color: #f5f5f5;
        font-weight: bold;
    }

    .details-button {
        padding: 6px 12px;
        background-color: #4a9eff;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
    }

    .details-button:hover {
        background-color: #357abd;
    }

    .pagination {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 20px;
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

    .error-message {
        color: red;
        text-align: center;
        margin: 10px 0;
    }

    .truncated-indicator {
        color: #4a9eff;
        font-weight: bold;
        cursor: help;
    }
</style>
