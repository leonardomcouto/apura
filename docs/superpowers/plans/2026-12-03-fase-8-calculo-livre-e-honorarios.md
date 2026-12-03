# Apura · Plano da Fase 8: Cálculo Livre e Honorários Independentes

**Fase:** 8 (expansão do MVP)  
**Escopo:** novo tipo de cálculo "livre" com datas independentes para correção e juros; honorários (já suportados) aplicáveis como multa  
**Data do plano:** 2026-12-03  
**Base legal:** legislação e jurisprudência (art. 523 do CPC; Súmulas do STJ)  
**Situação:** planejamento para revisão e aprovação

---

## 1. Visão Geral

Expandir o Apura para suportar **cálculo livre** (além de alimentos), permitindo:
- Lançamentos com data de correção e data de juros **independentes**
- Validação: se juros em branco, usar mesma data da correção
- Honorários como percentual (já existe, mas aplicável em cálculos livres)

**Exemplo numérico de referência** (a usar nos testes):
```
Lançamento: 1º/01/2024, R$ 1.000,00
Correção: de 1º/01/2024 até 31/10/2024 (IPCA)
Juros: de 1º/06/2024 até 31/10/2024 (1% a.m. simples)
  → Juros **não incidem** de jan a mai
  → Incidem sobre o valor corrigido a partir de jun
Honorários: 10% sobre o total (correção + juros)
```

---

## 2. Arquitetura da Mudança

### 2.1 Tipos de Dados (Motor)

**Estado atual:**
```typescript
Calculo.tipo: "alimentos"
Lancamento: { termoInicialCorrecao?, termoFinalCorrecao?, termoInicialJuros?, termoFinalJuros? }
// Juros e correção começam na mesma data por padrão
```

**Novo estado:**
```typescript
Calculo.tipo: "alimentos" | "livre"

// Já existe, sem mudança:
EncargosProprios {
  termoInicialCorrecao?: DataISO
  termoFinalCorrecao?: DataISO
  termoInicialJuros?: DataISO
  termoFinalJuros?: DataISO
  metodologia?: Metodologia
}
```

**Validação (nova regra do motor):**
- Se `termoInicialJuros` é nulo (ou omitido), usar `termoInicialCorrecao`
- Se `termoFinalJuros` é nulo, usar `termoFinalCorrecao`
- Aplicar a mesma regra em `encargos` globais (quando houver)

### 2.2 Interface (UI)

**Novo tipo de cálculo na tela inicial:**
- Seletor: "Execução de alimentos" vs "Cálculo livre"
- Se "Cálculo livre":
  - Esconde seções: Base, Lote de Prestações
  - Mostra: Data de Elaboração, Lançamentos (com edição manual)
  - Cada lançamento: data, valor, **data de correção, data de juros** (opcional)

---

## 3. Plano de Implementação (TDD)

### Fase 3a: Motor — Suporte a Datas Independentes

#### Tarefa 3a.1: Teste da validação "juros em branco"
**Arquivo:** `src/motor/calcular.test.ts`

```typescript
it("se termoInicialJuros é nulo, usar termoInicialCorrecao", () => {
  const lancamento: Lancamento = {
    id: "L1",
    tipo: "prestacao",
    data: "2024-01-01",
    valorInformado: "1000",
    encargos: {
      termoInicialCorrecao: "2024-01-01",
      termoFinalCorrecao: "2024-10-31",
      termoInicialJuros: undefined, // ← nulo
      termoFinalJuros: undefined,
    },
  };
  
  const resultado = calcular(
    { ...calculoLivre, lancamentos: [lancamento] },
    tabelaIpca()
  );
  
  const lc = resultado.lancamentos[0];
  // Juros devem começar em 2024-01-01 (mesma data da correção)
  expect(lc.juros.detalhe[0].de).toBe("2024-01-01");
});
```

**Verificação:** teste falha (motor não implementou)

#### Tarefa 3a.2: Implementar validação no motor
**Arquivo:** `src/motor/calcular.ts`

Na função `calcular()`, após receber o lançamento:
```typescript
function normalizarTermosJuros(encargos: EncargosProprios | undefined): EncargosProprios {
  if (!encargos) return undefined;
  
  return {
    ...encargos,
    termoInicialJuros: encargos.termoInicialJuros || encargos.termoInicialCorrecao,
    termoFinalJuros: encargos.termoFinalJuros || encargos.termoFinalCorrecao,
  };
}
```

**Verificação:** `npm test` passa (tarefa 3a.1)

#### Tarefa 3a.3: Teste com juros anteriores a correção
**Arquivo:** `src/motor/calcular.test.ts`

```typescript
it("juros podem começar antes da correção monetária", () => {
  const lancamento: Lancamento = {
    id: "L1",
    tipo: "prestacao",
    data: "2024-01-01",
    valorInformado: "1000",
    encargos: {
      termoInicialCorrecao: "2024-06-01", // correção começa em jun
      termoFinalCorrecao: "2024-10-31",
      termoInicialJuros: "2024-01-01",    // juros começam em jan
      termoFinalJuros: "2024-10-31",
    },
  };
  
  const resultado = calcular(
    { ...calculoLivre, lancamentos: [lancamento] },
    tabelaIpca()
  );
  
  const lc = resultado.lancamentos[0];
  // Juros de jan–mai sobre valor original (sem correção)
  // Juros de jun–out sobre valor corrigido
  expect(lc.juros.detalhe.length).toBeGreaterThan(1);
  expect(lc.juros.detalhe[0].de).toBe("2024-01-01");
});
```

**Verificação:** teste falha (motor precisa de ajuste na lógica de juros)

#### Tarefa 3a.4: Implementar juros independentes
**Arquivo:** `src/motor/juros.ts`

Modificar `jurosSimples()` para aceitar `termoInicialJuros` e `termoFinalJuros` separados:
```typescript
export function jurosSimples(
  valorBase: Decimal,
  dataInicio: DataISO,
  dataFim: DataISO,
  termoJurosInicio: DataISO,  // ← novo parâmetro
  termoJurosFim: DataISO,     // ← novo parâmetro
  percentualMensal: Decimal,
  indices: TabelaIndices
): DetalheJuros[] {
  // Se juros começam depois do valor corrigi, aplicar juros sobre valor original até então
  // Se juros começam antes da correção, aplicar juros sobre valor original
  // Depois que correção inicia, aplicar juros sobre valor corrigido
  
  // Lógica: processar mês a mês comparando datas de correção e juros
}
```

**Verificação:** `npm test` passa (tarefas 3a.1 e 3a.3)

#### Tarefa 3a.5: Teste com novo tipo "livre"
**Arquivo:** `src/motor/calcular.test.ts`

```typescript
it("cálculo tipo 'livre' é processado sem base de alimentos", () => {
  const calculo: Calculo = {
    formato: "apura/calculo@1",
    tipo: "livre", // ← novo
    id: generateId(),
    criadoEm: hoje(),
    atualizadoEm: hoje(),
    dataElaboracao: "2024-10-31",
    cabecalho: { defensor: "João", orgao: "DPDMS", processo: "", exequente: "", executado: "" },
    base: { periodos: [] }, // vazio para tipo livre
    lotes: {},
    lancamentos: [
      { id: "L1", tipo: "prestacao", data: "2024-01-01", valorInformado: "1000" },
      { id: "L2", tipo: "amortizacao", data: "2024-05-01", valorInformado: "-500" },
    ],
    metodologia: metodologiaPadrao(),
    acrescimos: { multaPercentual: "0", honorariosPercentual: "10" },
    observacoes: "",
  };
  
  const resultado = calcular(calculo, tabelaIpca());
  expect(resultado.tipo).toBe("livre");
  expect(resultado.lancamentos.length).toBe(2);
});
```

**Verificação:** teste falha (motor rejeita tipo "livre")

#### Tarefa 3a.6: Aceitar tipo "livre" no motor
**Arquivo:** `src/compartilhado/tipos.ts`

```typescript
export type TipoCalculo = "alimentos" | "livre";

export interface Calculo {
  formato: "apura/calculo@1";
  tipo: TipoCalculo; // ← muda de "alimentos" apenas
  // ... resto igual
}
```

**Arquivo:** `src/motor/calcular.ts`

```typescript
export function calcular(calculo: Calculo, indices: TabelaIndices): Resultado {
  // Validação do tipo
  if (calculo.tipo !== "alimentos" && calculo.tipo !== "livre") {
    avisos.push(`Tipo de cálculo inválido: ${calculo.tipo}`);
    return resultadoVazio();
  }
  
  // Se tipo livre, pular lógica de base de alimentos
  const lancamentosParaProcessar = calculo.tipo === "livre"
    ? calculo.lancamentos
    : gerarPrestacoesPelaBase(calculo, indices);
  
  // ... resto do motor (igual para ambos)
}
```

**Verificação:** `npm test` passa (tarefas 3a.1, 3a.3, 3a.5)

#### Tarefa 3a.7: Teste de honorários em cálculo livre
**Arquivo:** `src/motor/calcular.test.ts`

```typescript
it("honorários aplicados em cálculo livre como percentual", () => {
  const calculo: Calculo = {
    // ... (tipo: "livre", lancamentos: [...])
    acrescimos: { multaPercentual: "0", honorariosPercentual: "10" },
  };
  
  const resultado = calcular(calculo, tabelaIpca());
  const totalDevido = resultado.totais.totalDevido; // ex: R$ 1.050
  const honorarios = resultado.totais.honorarios; // ex: R$ 105 (10%)
  
  expect(resultado.totais.totalGeral).toBe(
    totalDevido.plus(resultado.totais.multa).plus(honorarios)
  );
});
```

**Verificação:** teste passa (honorários já funcionam)

---

### Fase 3b: Interface — Suporte a Novo Tipo

#### Tarefa 3b.1: Teste da seleção de tipo
**Arquivo:** `src/ui/App.test.tsx`

```typescript
it("tela exibe seletor de tipo de cálculo", async () => {
  const { getByRole, getByText } = render(<App ambiente={ambienteDeTesteFalso()} />);
  
  const seletor = getByRole("combobox", { name: /tipo de cálculo/i });
  expect(seletor).toBeInTheDocument();
  
  // Opções: "Execução de alimentos", "Cálculo livre"
});
```

**Verificação:** teste falha

#### Tarefa 3b.2: Adicionar seletor no App
**Arquivo:** `src/ui/App.tsx` (seção principal)

```typescript
const [tipoCalculoSelecionado, setTipoCalculoSelecionado] = useState<"alimentos" | "livre">("alimentos");

return (
  <>
    <select value={tipoCalculoSelecionado} onChange={(e) => setTipoCalculoSelecionado(e.target.value as "alimentos" | "livre")}>
      <option value="alimentos">Execução de alimentos</option>
      <option value="livre">Cálculo livre</option>
    </select>
    
    {tipoCalculoSelecionado === "alimentos" && <Base />}
    {tipoCalculoSelecionado === "alimentos" && <LotePrestacoes />}
    
    <Lancamentos />
    <Encargos />
  </>
);
```

**Verificação:** `npm test` passa

#### Tarefa 3b.3: Formulário de lançamento com datas independentes
**Arquivo:** `src/ui/componentes/CampoLancamento.test.tsx`

```typescript
it("lançamento exibe campos de data de correção e data de juros", async () => {
  const { getByLabelText } = render(
    <CampoLancamento 
      lancamento={lancamentoLivre} 
      onChange={mockOnChange}
    />
  );
  
  expect(getByLabelText(/data de correção/i)).toBeInTheDocument();
  expect(getByLabelText(/data de juros/i)).toBeInTheDocument();
});
```

**Verificação:** teste falha

#### Tarefa 3b.4: Componente de edição de lançamento
**Arquivo:** `src/ui/componentes/CampoLancamento.tsx` (novo ou estendido)

```typescript
<div>
  <label>Data de Correção</label>
  <input 
    type="date"
    value={lancamento.encargos?.termoInicialCorrecao || ""}
    onChange={(e) => atualizar({ encargos: { ...encargos, termoInicialCorrecao: e.target.value } })}
  />
</div>

<div>
  <label>Data de Juros (deixe em branco para usar mesma data da correção)</label>
  <input 
    type="date"
    value={lancamento.encargos?.termoInicialJuros || ""}
    onChange={(e) => atualizar({ encargos: { ...encargos, termoInicialJuros: e.target.value } })}
  />
  <span className="ajuda">ⓘ Se deixado em branco, os juros começarão na mesma data da correção.</span>
</div>
```

**Verificação:** `npm test` passa

---

### Fase 3c: Integração e Validação

#### Tarefa 3c.1: Teste E2E — Cálculo Livre Completo
**Arquivo:** `src/ui/App.test.tsx`

```typescript
it("fluxo completo: novo cálculo livre com datas independentes", async () => {
  const { getByRole, getByDisplayValue } = render(<App ambiente={ambienteDeTesteFalso()} />);
  
  // Seleciona tipo "Cálculo livre"
  const seletor = getByRole("combobox", { name: /tipo de cálculo/i });
  fireEvent.change(seletor, { target: { value: "livre" } });
  
  // Adiciona lançamento
  fireEvent.click(getByRole("button", { name: /adicionar lançamento/i }));
  
  // Preenche dados
  fireEvent.change(getByLabelText(/valor/i), { target: { value: "1000" } });
  fireEvent.change(getByLabelText(/data de correção/i), { target: { value: "2024-01-01" } });
  fireEvent.change(getByLabelText(/data de juros/i), { target: { value: "2024-06-01" } });
  
  // Verifica resultado
  const totalDevido = getByDisplayValue(/1050/); // valor + correção + juros
  expect(totalDevido).toBeInTheDocument();
});
```

**Verificação:** teste passa

#### Tarefa 3c.2: Caso de Referência — Cálculo Livre com Juros Independentes
**Arquivo:** `src/motor/casos/2026-12-03-judicial-livre-juros-independentes.json`

```json
{
  "formato": "apura/caso-de-referencia@1",
  "nome": "Cálculo livre com juros anterior a correção",
  "fonte": "Exemplo jurídico: juros de responsabilidade extracontratual desde o evento; correção desde liquidação",
  "calculo": {
    "formato": "apura/calculo@1",
    "tipo": "livre",
    "id": "ref-livre-001",
    "dataElaboracao": "2024-10-31",
    "lancamentos": [
      {
        "id": "L1",
        "tipo": "prestacao",
        "data": "2024-01-01",
        "valorInformado": "1000",
        "encargos": {
          "termoInicialCorrecao": "2024-06-01",
          "termoFinalCorrecao": "2024-10-31",
          "termoInicialJuros": "2024-01-01",
          "termoFinalJuros": "2024-10-31"
        }
      }
    ],
    "acrescimos": { "multaPercentual": "0", "honorariosPercentual": "10" }
  },
  "indices": { "consultadoEm": "2024-10-31T23:59:59-03:00", "series": { "433": { "2024-01": { "valor": "0.3421", "fonte": "embutida", "obtidoEm": "2024-02-01T10:00:00-03:00" }, ... } } },
  "esperado": {
    "lancamentos": [
      {
        "id": "L1",
        "corrigido": "1051.23",
        "jurosValor": "52.56",
        "atualizado": "1103.79"
      }
    ],
    "totais": {
      "totalDevido": "1103.79",
      "multa": "0",
      "honorarios": "110.38",
      "totalGeral": "1214.17"
    }
  }
}
```

**Verificação:** `npm run test` passa (caso testado automaticamente)

---

## 4. Commits e Verificação

### Commit 1: Motor — Validação de Datas
```bash
git add src/motor/calcular.test.ts src/motor/calcular.ts src/compartilhado/tipos.ts
git commit -m "motor: validar juros em branco com data de correção (tarefas 3a.1–3a.6)"
npm run verificar
```

### Commit 2: Motor — Juros Independentes
```bash
git add src/motor/juros.ts src/motor/calcular.test.ts
git commit -m "motor: permitir data de juros anterior a correção (tarefa 3a.4–3a.7)"
npm run verificar
```

### Commit 3: Interface — Novo Tipo de Cálculo
```bash
git add src/ui/App.tsx src/ui/App.test.tsx src/compartilhado/tipos.ts
git commit -m "ui: seletor de tipo de cálculo (alimentos, livre)"
npm run verificar
```

### Commit 4: Interface — Campos de Data Independentes
```bash
git add src/ui/componentes/CampoLancamento.tsx src/ui/componentes/CampoLancamento.test.tsx
git commit -m "ui: campos de data de correção e juros em lançamento"
npm run verificar
```

### Commit 5: Integração — Caso de Referência
```bash
git add src/motor/casos/2026-12-03-judicial-livre-juros-independentes.json
git commit -m "motor: caso de referência para cálculo livre com juros independentes"
npm run verificar
```

---

## 5. Pontos de Validação Jurídica

Após implementação, confirmar com o responsável:

1. **Juros anteriores a correção**: conforme Súmula 54 do STJ (responsabilidade extracontratual)?
2. **Honorários**: aplicável em cálculos livres conforme art. 523, §1º do CPC?
3. **Relatório**: texto de metodologia para cálculo livre descreve termos separados?

---

## 6. Próximos Passos (Depois desta Fase)

- Fase 8b: Relatório para cálculo livre (texto de metodologia)
- Fase 9: Danos morais (especialização de cálculo livre)
- Fase 10: Honorários à Defensoria (novo gerador de lançamentos)

---

## 7. Referências

- Visão do produto (§3, tipos de cálculo): `docs/superpowers/specs/2026-10-10-apura-visao-do-produto.md`
- Design do MVP (§4.4, evoluções): `docs/superpowers/specs/2026-10-10-apura-mvp-alimentos-design.md`
- CLAUDE.md (regras obrigatórias): `CLAUDE.md`

**Responsável pela validação jurídica:** a confirmar com o coordenador de TI da DPE-MS.
