<script lang="ts">
    import { onMount } from "svelte";

    interface Moeda {
        nome: string;
        simbolo: string;
    }

    interface Cotacao {
        cotacao_compra: number;
        cotacao_venda: number;
        data_hora_cotacao: string;
    }

    interface Resultado{
        valor: number;
        simbolo: string;
    }

    let moedas: Moeda[] = [];
    let de = "BRL";
    let para = "USD";
    let valor = 1;
    let data = "";
    let resultado: Resultado | null = null;
    

    onMount(async () => {
        const res = await fetch("https://brasilapi.com.br/api/cambio/v1/moedas");
        moedas = await res.json();
    });

    async function getCotacao(moeda: string, data: string): Promise<number> {
        if (moeda === "BRL") return 1;

        const res = await fetch(
            `https://brasilapi.com.br/api/cambio/v1/cotacao/${moeda}/${data}`,
        );

        if (!res.ok) throw new Error("Erro ao buscar cotação");

        const json = await res.json();
        const lista: Cotacao[] = json.cotacoes;

        if (!lista?.length) throw new Error("Sem dados para essa data");

        const ultima = lista[lista.length - 1];
        return (ultima.cotacao_compra + ultima.cotacao_venda) / 2;
    }

    async function converter() {
        if (!data) {
            alert("Selecione uma data");
            return;
        }

        try {
          
            const cotOri = await getCotacao(de, data);
            const cotDest = await getCotacao(para, data);

            resultado = {valor: valor * (cotOri / cotDest), simbolo: para};
        } catch (err) {
            console.error(err);
            alert("Erro ao converter.");
        }
    }
</script>

<div class="container">
    <h2>Conversor Universal</h2>

    <div class="field">
        <label for="valor">Valor:</label>
        <input id="valor" type="number" bind:value={valor} step="0.01" />
    </div>

    <div class="field">
        <label for="de">De:</label>
        <select id="de" bind:value={de}>
            <option value="BRL">BRL - Real</option>
            {#each moedas as m}
                <option value={m.simbolo}>{m.simbolo} - {m.nome}</option>
            {/each}
        </select>
    </div>

    <div class="field">
        <label for="para">Para:</label>
        <select id="para" bind:value={para}>
            <option value="BRL">BRL - Real</option>
            {#each moedas as m}
                <option value={m.simbolo}>{m.simbolo} - {m.nome}</option>
            {/each}
        </select>
    </div>

    <div class="field">
        <label for="data">Data:</label>
        <input id="data" type="date" bind:value={data} />
    </div>

    <button class="btn" on:click={converter}>Converter</button>

    {#if resultado !== null}
        <div class="resultado">
            <h3>Resultado</h3>
            <p>{resultado.valor.toFixed(4)} {resultado.simbolo}</p>
        </div>
    {/if}
</div>

<style>
    .container {
        max-width: 420px;
        margin: 40px auto;
        padding: 24px;
        background: #ffffff;
        border-radius: 14px;
        box-shadow: 0 4px 18px rgba(0, 0, 0, 0.12);
        font-family: "Inter", sans-serif;
    }

    h2 {
        text-align: center;
        margin-bottom: 20px;
        font-size: 1.7rem;
        color: #333;
    }

    .field {
        display: flex;
        flex-direction: column;
        margin-bottom: 16px;
    }

    label {
        margin-bottom: 6px;
        font-size: 0.92rem;
        color: #444;
        font-weight: 500;
    }

    input, select {
        padding: 10px 12px;
        border-radius: 8px;
        border: 1px solid #ccc;
        font-size: 1rem;
        outline: none;
        transition: border 0.2s, box-shadow 0.2s;
    }

    input:focus, select:focus {
        border-color: #0077ff;
        box-shadow: 0 0 4px rgba(0, 119, 255, 0.4);
    }

    .btn {
        width: 100%;
        padding: 12px;
        margin-top: 8px;
        background: #0077ff;
        color: white;
        border: none;
        font-size: 1rem;
        border-radius: 8px;
        cursor: pointer;
        transition: background 0.2s;
    }

    .btn:hover {
        background: #005fcc;
    }

    .resultado {
        margin-top: 20px;
        text-align: center;
        background: #f4f8ff;
        padding: 16px;
        border-radius: 10px;
        border: 1px solid #d6e6ff;
    }

    .resultado h3 {
        margin-bottom: 6px;
        color: #005fcc;
    }

    .resultado p {
        font-size: 1.4rem;
        font-weight: bold;
        color: #003f88;
    }
</style>
