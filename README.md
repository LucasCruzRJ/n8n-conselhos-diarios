# Coletor automático de conselhos (n8n)

Workflow simples no n8n que busca um conselho aleatório em inglês na [Advice Slip API](https://api.adviceslip.com/) e vai acumulando os resultados num arquivo CSV, um por linha, rodando sozinho a cada dia.

Fiz esse projeto pra praticar a lógica de um pipeline de coleta de dados (ETL bem básico): buscar algo de uma fonte externa, tratar o dado e persistir num arquivo, sem precisar escrever tudo em código do zero.

## Como funciona

```
Schedule Trigger (a cada dia)
  → HTTP Request (busca um conselho na Advice Slip API)
  → Edit Fields (mantém só o campo do conselho, descarta o id)
  → Read File (lê o CSV existente, se houver)
  → Code (JavaScript) (junta o conteúdo antigo com a nova linha)
  → Write File (salva o CSV atualizado)
```

## Como importar

1. Baixe o arquivo `workflow.json` deste repositório
2. No n8n, vá em **Import from File** e selecione o arquivo
3. No nó de leitura e no nó de escrita, ajuste o caminho do arquivo CSV pra um local válido na sua máquina
4. Publique o workflow pra ele rodar automaticamente
