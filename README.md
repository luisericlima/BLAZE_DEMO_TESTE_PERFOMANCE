# 🚀 Teste Técnico de Performance - BlazeDemo

Projeto de teste de performance para o fluxo:

- **URL**: `https://www.blazedemo.com`
- **Cenário**: compra de passagem aerea com sucesso
- **Ferramenta**: Apache JMeter 5.6.3

## 📂 Estrutura do projeto

- `perf/load_test.jmx`: teste de carga (alvo de 250 req/s no fluxo de compra)
- `perf/spike_test.jmx`: teste de pico
- `results/`: arquivos `.jtl` gerados nas execuções
- `reports/`: dashboards HTML gerados pelo JMeter

## 📋 Pre-requisitos

- Windows + PowerShell
- Java (JDK/JRE) instalado e no `PATH`
- Apache JMeter instalado na maquina e acessivel via comando `jmeter` (ou caminho absoluto para `jmeter.bat`)

## Como executar os testes

No diretório raiz do projeto (`testePerformance`):

### 1) Teste de carga

```powershell
jmeter -n -t "perf/load_test.jmx" -l "results/load_test_run.jtl"
```

### 2) Teste de pico

```powershell
jmeter -n -t "perf/spike_test.jmx" -l "results/spike_test_run.jtl"
```

### 3) Gerar dashboard HTML (opcional)

```powershell
jmeter -g "results/load_test_run.jtl" -o "reports/load_report"
jmeter -g "results/spike_test_run.jtl" -o "reports/spike_report"
```

> Se ocorrer erro de linha corrompida no `.jtl` (ex.: mismatch de colunas), execute novamente e limpe linhas invalidas antes de gerar o dashboard.

## Validação do critério de aceitação

Critério:

- **250 requisições por segundo**
- **90th percentil (p90) menor que 2 segundos**

Para validar no **fluxo completo** (label da transação `Compra de Passagem - Carga`), use:

```powershell
$data = Import-Csv "results/load_test_run.jtl" | Where-Object { $_.label -eq "Compra de Passagem - Carga" }
$sorted = $data | Sort-Object {[int]$_.elapsed}
$idx = [math]::Ceiling($sorted.Count * 0.9) - 1
$p90 = [int]$sorted[$idx].elapsed
$start = ($data | Measure-Object -Property timeStamp -Minimum).Minimum
$end = ($data | Measure-Object -Property timeStamp -Maximum).Maximum
$rps = $data.Count / (($end - $start)/1000.0)
"RPS={0:N2} | P90={1} ms | Amostras={2}" -f $rps, $p90, $data.Count
```

Aprovação:

- `RPS >= 250`
- `P90 < 2000`

## 📊 Relatório de execução (status atual)

Com base nas execuções realizadas:

- o plano **não sustentou 250 req/s** no fluxo de compra
- o tempo de resposta em carga elevada degradou, impedindo manter a vazão alvo
- como consequencia, o criterio combinado (**250 req/s + p90 < 2s**) ficou **reprovado**

## Conclusão

No estado atual da aplicação e do ambiente de teste, o cenário de carga com requisito de `250 req/s` e `p90 < 2s` para o fluxo completo de compra **não foi satisfatorio**.

Principais motivos observados:

- latência elevada durante carga alta
- aumento de erros sob maior concorrencia
- limitação da taxa real mesmo com configuração de throughput

## Considerações finais

- O JMeter foi configurado para exercitar o fluxo real (`reserve.php` -> `purchase.php` -> `confirmation.php`) com asserção de sucesso.
- Para melhoria de estabilidade e alcance da meta, recomenda-se:
  - Melhoria de infraestrutura e aplicação
  - revisão de concorrencia, conexões e gargalos de backend
  - nova rodada de testes.
