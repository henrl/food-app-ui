<script lang="ts">
    let searchQuery = '';
    let searchResults: Array<{name: string, description: string}> = [];
    let currentPage = 1;
    const itemsPerPage = 5;

    function handleSearch() {
        if (!searchQuery.trim()) return;
        // TODO: Implement actual search logic
        // Placeholder data for demonstration
        searchResults = [
            { name: 'Coffee', description: 'Hot brewed beverage' },
            { name: 'Green Tea', description: 'Antioxidant-rich tea' },
            { name: 'Pizza', description: 'Italian dish with cheese and toppings' },
            { name: 'Sushi', description: 'Japanese rice and fish dish' },
            { name: 'Burger', description: 'Sandwich with meat patty' },
            { name: 'Salad', description: 'Fresh vegetables with dressing' }
        ];
    }

    function handleKeyPress(event: KeyboardEvent) {
        if (event.key === 'Enter') {
            handleSearch();
        }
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

    function showDetails(item: {name: string, description: string}) {
        // TODO: Implement details view
        console.log('Showing details for:', item.name);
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
    <button class="search-button" on:click={handleSearch}>Search</button>
</div>

{#if searchResults.length > 0}
    <div class="results-container">
        <table>
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Description</th>
                    <th>Action</th>
                </tr>
            </thead>
            <tbody>
                {#each displayedResults as item}
                    <tr>
                        <td>{item.name}</td>
                        <td>{item.description}</td>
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
</style>
