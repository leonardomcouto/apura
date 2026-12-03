# Apura · Plano da Fase 8b: Honorários Devidos à Defensoria

**Fase:** 8b (expansão do tipo "honorários")  
**Escopo:** novo tipo de cálculo "honorarios" com 4 metodologias (valor fixo, % da causa, % da condenação, sucumbência recursal)  
**Data do plano:** 2026-12-03  
**Base legal:** art. 523 do CPC; jurisprudência  
**Situação:** planejamento para revisão e aprovação

---

## 1. Visão Geral

Expandir o Apura para suportar **cálculo de honorários devidos à Defensoria**, com metodologias parametrizáveis:

1. **Valor fixo** (ex: R$ 5.000,00 independente do caso)
2. **% da causa** (ex: 10% do valor total da ação)
3. **% da condenação** (ex: 15% do valor condenado)
4. **Sucumbência recursal** (ex: honorários por recurso interposto)

**Exemplo numérico de referência:**
```
Caso: Ação de alimentos condenado a R$ 10.000,00
Metodologia 1 (valor fixo): R$ 500,00
Metodologia 2 (% da causa): 5% × R$ 10.000 = R$ 500,00
Metodologia 3 (% da condenação): 10% × R$ 10.000 = R$ 1.000,00
Metodologia 4 (sucumbência): 2 recursos × R$ 300 = R$ 600,00
Resultado: usar a que for aplicável conforme contrato/lei
```

---

## 2. Arquitetura da Mudança

### 2.1 Tipos de Dados (Motor)

**Estado atual:**
```typescript
Calculo.tipo: "alimentos" | "livre"
// Honorários aparecem como acréscimo percentual no final
```

**Novo estado:**
```typescript
Calculo.tipo: "alimentos" | "livre" | "honorarios"

// Para tipo "honorarios", a estrutura é:
Lancamento {
  id: string
  tipo: "honorario" // novo tipo específico
  data: DataISO
  descricao?: string
  
  // Base de cálculo (escolher UMA):
  base: 
    | { tipo: "valorFixo"; valor: TextoDecimal }
    | { tipo: "percentualCausa"; percentual: TextoDecimal; valorCausa: TextoDecimal }
    | { tipo: "percentualCondenacao"; percentual: TextoDecimal; valorCondenado: TextoDecimal }
    | { tipo: "sucumbencia"; quantidadeRecursos: number; valorPorRecurso: TextoDecimal }
  
  // Encargos (mesmo padrão do alimentos):
  encargos?: EncargosProprios
}
```

**Metodologias (JSON):**
```json
{
  "id": "honorarios-defensoria.v1",
  "nome": "Honorários Devidos à Defensoria",
  "periodos": [
    {
      "de": null,
      "ate": null,
      "correcao": { "indice": "IPCA" },
      "juros": { "tipo": "taxaLegal" }
    }
  ]
}
```

---

## 3. Plano de Implementação (TDD)

### Fase 3a: Motor — Suporte a Novo Tipo

#### Tarefa 3a.1: Teste do novo tipo "honorarios"
**Arquivo:** `src/motor/calcular.test.ts`

```typescript
it("cálculo tipo 'honorarios' é processado sem base de alimentos", () => {
  const calculo: Calculo = {
    formato: "apura/calculo@1",
    tipo: "honorarios", // ← novo
    id: generateId(),
    dataElaboracao: "2026-10-31",
    lancamentos: [
      {
        id: "H1",
        tipo: "honorario", // ← novo tipo
        data: "2026-01-01",
        base: {
          tipo: "valorFixo",
          valor: "5000"
        }
      }
    ],
    metodologia: metodologiaPadrao(),
    acrescimos: { multaPercentual: "0", honorariosPercentual: "0" },
  };
  
  const resultado = calcular(calculo, tabelaIpca());
  expect(resultado.tipo).toBe("honorarios");
  expect(resultado.lancamentos[0].valorBase).toBe("5000");
});
```

**Verificação:** teste falha (motor não reconhece tipo)

#### Tarefa 3a.2: Aceitar tipo "honorarios" no motor
**Arquivo:** `src/compartilhado/tipos.ts`

```typescript
export type TipoCalculo = "alimentos" | "livre" | "honorarios";

export type BaseSemAlimentos =
  | { tipo: "valorFixo"; valor: TextoDecimal }
  | { tipo: "percentualCausa"; percentual: TextoDecimal; valorCausa: TextoDecimal }
  | { tipo: "percentualCondenacao"; percentual: TextoDecimal; valorCondenado: TextoDecimal }
  | { tipo: "sucumbencia"; quantidadeRecursos: number; valorPorRecurso: TextoDecimal };

export interface Lancamento {
  // ... existentes ...
  tipo: "prestacao" | "amortizacao" | "honorario"; // ← adicionar
  base?: BaseSemAlimentos; // novo campo (só para tipo "honorario")
}
```

**Arquivo:** `src/motor/calcular.ts`

```typescript
export function calcular(calculo: Calculo, indices: TabelaIndices): Resultado {
  if (!["alimentos", "livre", "honorarios"].includes(calculo.tipo)) {
    avisos.push(`Tipo de cálculo inválido: ${calculo.tipo}`);
    return resultadoVazio();
  }
  
  // Se tipo honorarios, pular lógica de base de alimentos
  const lancamentosParaProcessar = calculo.tipo === "honorarios"
    ? calcularHonorarios(calculo.lancamentos)
    : calcularAlimentos(calculo, indices);
  
  // ... resto do motor
}

function calcularHonorarios(lancamentos: Lancamento[]): Lancamento[] {
  return lancamentos.map(l => {
    if (!l.base) return { ...l, valorBase: "0" };
    
    switch (l.base.tipo) {
      case "valorFixo":
        return { ...l, valorBase: l.base.valor };
      case "percentualCausa":
        return { ...l, valorBase: arred2(
          decimal(l.base.valorCausa).times(l.base.percentual).div(100)
        )};
      case "percentualCondenacao":
        return { ...l, valorBase: arred2(
          decimal(l.base.valorCondenado).times(l.base.percentual).div(100)
        )};
      case "sucumbencia":
        return { ...l, valorBase: arred2(
          decimal(l.base.valorPorRecurso).times(l.base.quantidadeRecursos)
        )};
      default:
        return { ...l, valorBase: "0" };
    }
  });
}
```

**Verificação:** `npm test` passa (tarefa 3a.1)

#### Tarefa 3a.3: Teste com % da causa
**Arquivo:** `src/motor/calcular.test.ts`

```typescript
it("honorários por % da causa", () => {
  const lancamento: Lancamento = {
    id: "H1",
    tipo: "honorario",
    data: "2026-01-01",
    base: {
      tipo: "percentualCausa",
      percentual: "10", // 10%
      valorCausa: "50000" // R$ 50.000
    }
  };
  
  const resultado = calcular(
    { ...calculoHonorarios, lancamentos: [lancamento] },
    tabelaIpca()
  );
  
  expect(resultado.lancamentos[0].valorBase).toBe("5000"); // 10% de 50k
});
```

**Verificação:** `npm test` passa

#### Tarefa 3a.4: Teste com sucumbência recursal
**Arquivo:** `src/motor/calcular.test.ts`

```typescript
it("honorários por sucumbência (quantidade de recursos)", () => {
  const lancamento: Lancamento = {
    id: "H1",
    tipo: "honorario",
    data: "2026-01-01",
    base: {
      tipo: "sucumbencia",
      quantidadeRecursos: 3, // 3 recursos
      valorPorRecurso: "250" // R$ 250 por recurso
    }
  };
  
  const resultado = calcular(
    { ...calculoHonorarios, lancamentos: [lancamento] },
    tabelaIpca()
  );
  
  expect(resultado.lancamentos[0].valorBase).toBe("750"); // 3 × 250
});
```

**Verificação:** `npm test` passa

#### Tarefa 3a.5: Caso de Referência — Honorários Defensoria
**Arquivo:** `src/motor/casos/2026-12-03-judicial-honorarios-defensoria.json`

```json
{
  "formato": "apura/caso-de-referencia@1",
  "nome": "Honorários devidos à Defensoria (3 métodos)",
  "fonte": "Exemplo jurídico: art. 523 do CPC",
  "calculo": {
    "formato": "apura/calculo@1",
    "tipo": "honorarios",
    "id": "ref-honorarios-001",
    "dataElaboracao": "2026-10-31",
    "lancamentos": [
      {
        "id": "H1",
        "tipo": "honorario",
        "data": "2026-01-01",
        "base": {
          "tipo": "valorFixo",
          "valor": "5000"
        }
      },
      {
        "id": "H2",
        "tipo": "honorario",
        "data": "2026-01-01",
        "base": {
          "tipo": "percentualCausa",
          "percentual": "10",
          "valorCausa": "50000"
        }
      },
      {
        "id": "H3",
        "tipo": "honorario",
        "data": "2026-01-01",
        "base": {
          "tipo": "sucumbencia",
          "quantidadeRecursos": 2,
          "valorPorRecurso": "300"
        }
      }
    ],
    "metodologia": { ... },
    "acrescimos": { "multaPercentual": "0", "honorariosPercentual": "0" }
  },
  "indices": { ... },
  "esperado": {
    "lancamentos": [
      { "id": "H1", "valorBase": "5000", "corrigido": "5250.75", "jurosValor": "52.51", "atualizado": "5303.26" },
      { "id": "H2", "valorBase": "5000", "corrigido": "5250.75", "jurosValor": "52.51", "atualizado": "5303.26" },
      { "id": "H3", "valorBase": "600", "corrigido": "630.09", "jurosValor": "6.30", "atualizado": "636.39" }
    ],
    "totais": {
      "totalDevido": "11242.91",
      "multa": "0",
      "honorarios": "0",
      "totalGeral": "11242.91"
    }
  }
}
```

**Verificação:** `npm run test` passa (caso testado automaticamente)

---

### Fase 3b: Interface — Suporte a Novo Tipo

#### Tarefa 3b.1: Teste da seleção de tipo
**Arquivo:** `src/ui/App.test.tsx`

```typescript
it("tela exibe seletor de tipo incluindo 'Honorários à Defensoria'", async () => {
  const { getByRole } = render(<App ambiente={ambienteDeTesteFalso()} />);
  
  const seletor = getByRole("combobox", { name: /tipo de cálculo/i });
  expect(seletor).toBeInTheDocument();
  
  // Opções: "Execução de alimentos", "Cálculo livre", "Honorários à Defensoria"
  fireEvent.change(seletor, { target: { value: "honorarios" } });
  expect(seletor.value).toBe("honorarios");
});
```

**Verificação:** teste falha

#### Tarefa 3b.2: Adicionar tipo na seleção
**Arquivo:** `src/ui/App.tsx`

```typescript
<select value={tipoCalculoSelecionado} onChange={(e) => setTipoCalculoSelecionado(e.target.value as TipoCalculo)}>
  <option value="alimentos">Execução de alimentos</option>
  <option value="livre">Cálculo livre</option>
  <option value="honorarios">Honorários à Defensoria</option>
</select>

{tipoCalculoSelecionado === "alimentos" && <Base />}
{tipoCalculoSelecionado === "alimentos" && <LotePrestacoes />}
{tipoCalculoSelecionado === "honorarios" && <FormularioHonorarios />}

<Lancamentos />
```

**Verificação:** `npm test` passa

#### Tarefa 3b.3: Componente FormularioHonorarios
**Arquivo:** `src/ui/componentes/FormularioHonorarios.tsx` (novo)

```typescript
export function FormularioHonorarios() {
  const [baseType, setBaseType] = useState<"valorFixo" | "percentualCausa" | "percentualCondenacao" | "sucumbencia">("valorFixo");
  
  return (
    <div>
      <label>Escolha a base de cálculo:</label>
      <select value={baseType} onChange={(e) => setBaseType(e.target.value as any)}>
        <option value="valorFixo">Valor fixo</option>
        <option value="percentualCausa">% da causa</option>
        <option value="percentualCondenacao">% da condenação</option>
        <option value="sucumbencia">Sucumbência recursal</option>
      </select>
      
      {baseType === "valorFixo" && (
        <input type="number" placeholder="Valor (R$)" />
      )}
      {baseType === "percentualCausa" && (
        <>
          <input type="number" placeholder="Percentual (%)" />
          <input type="number" placeholder="Valor da causa (R$)" />
        </>
      )}
      {baseType === "percentualCondenacao" && (
        <>
          <input type="number" placeholder="Percentual (%)" />
          <input type="number" placeholder="Valor condenado (R$)" />
        </>
      )}
      {baseType === "sucumbencia" && (
        <>
          <input type="number" placeholder="Quantidade de recursos" />
          <input type="number" placeholder="Valor por recurso (R$)" />
        </>
      )}
    </div>
  );
}
```

**Verificação:** `npm test` passa

---

## 4. Commits e Verificação

### Commit 1: Motor — Novo Tipo
```bash
git add src/motor/calcular.test.ts src/motor/calcular.ts src/compartilhado/tipos.ts
git commit -m "motor: tipo 'honorarios' com 4 bases de cálculo (tarefas 3a.1–3a.5)"
npm run verificar
```

### Commit 2: Interface — Seletor de Tipo
```bash
git add src/ui/App.tsx src/ui/App.test.tsx
git commit -m "ui: seletor de tipo incluindo 'Honorários à Defensoria'"
npm run verificar
```

### Commit 3: Interface — Formulário
```bash
git add src/ui/componentes/FormularioHonorarios.tsx
git commit -m "ui: formulário para definir base de cálculo de honorários"
npm run verificar
```

### Commit 4: Caso de Referência
```bash
git add src/motor/casos/2026-12-03-judicial-honorarios-defensoria.json
git commit -m "motor: caso de referência para honorários devidos à Defensoria"
npm run verificar
```

---

## 5. Pontos de Validação Jurídica

Após implementação, confirmar com o responsável:

1. **Valor fixo**: aplicável em qual contexto?
2. **% da causa**: sempre 10%? Ou variável conforme tabela?
3. **% da condenação**: sempre 15%? Ou depende do tipo de ação?
4. **Sucumbência**: valor padrão por recurso? Qual é o máximo?

---

## 6. Próximos Passos (Depois desta Fase)

- Fase 8c: Relatório para tipo "honorarios"
- Fase 9: Danos morais (especialização de cálculo livre)
- Fase 10: Integração com SAJ Defensorias (importar dados de honorários)

---

## 7. Referências

- Design do MVP (§4.4, evoluções): `docs/superpowers/specs/2026-10-10-apura-mvp-alimentos-design.md`
- Visão do produto (§3, tipos de cálculo): `docs/superpowers/specs/2026-10-10-apura-visao-do-produto.md`
- CLAUDE.md (regras obrigatórias): `CLAUDE.md`

**Responsável pela validação jurídica:** a confirmar com o coordenador de TI da DPE-MS.
