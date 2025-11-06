# 📡 IEEE 802.11a OFDM Receiver – Week 2 Notes

## Understand the OFDM Sync Short block

- The OFDM Sync Short block performs frame detection.
- It decides when a Wi-fi (802.11a) frame starts.

- It does this by detecting the short training sequence at the beginning of every OFDM frame.
- The short preamble consists of a 16-sample pattern repeated 10 times → this repetition makes the autocorrelation high during this section.

## What the Block Actually Does

-It receives: 
- The raw complex samples s[n]; 
- The normalized autocorrelation coefficient c[n];

-It:

1. **Monitors** the value of `c[n]` to detect the presence of the short training sequence.
2. **Confirms the start of a frame** when `c[n]` remains above the threshold for **≥ 3 consecutive samples**, ensuring the detection is stable and not triggered by noise.
3. **Opens a “valve”** and forwards a fixed number of samples to the subsequent blocks in the receive chain.
4. **If no plateau is detected**, all incoming samples are **discarded**.
-This block does not perform any decoding. Its sole function is to detect the start of a frame and forward the corresponding samples to the next processing stages.

## Meaning of the Threshold

Threshold is applied to the normalized autocorrelation:

𝑐[𝑛]=∣𝑎[𝑛]∣ / 𝑝[𝑛]

-𝑎[n]: autocorrelation over lag 16
-p[n]: average signal power

Interpretation:
- High c[n] → strong repetitive pattern present → likely short preamble.
- Low c[n] → random samples/no frame.

The threshold defines how “clear” the repetition must be to consider it a frame.

## Effect of Changing the Threshold

| Threshold Setting | Efeito | Consequência |
|------------------|--------|--------------|
| **Demasiado Baixo** | Ruído pode ultrapassar o limiar | **Deteções falsas** → o receptor encaminha amostras que não pertencem a nenhum quadro → falhas no processamento seguinte |
| **Demasiado Alto** | O pré-âmbulo verdadeiro pode não atingir o limiar | **Quadros não detetados** → redução da probabilidade de deteção |
| **Ajuste Ótimo** | Apenas o pré-âmbulo curto verdadeiro excede o limiar de forma consistente | **Deteção estável e fiável** do início do quadro |

### Efeito da Dimensão da Janela (`Nwin`) na Deteção do Pré-Âmbulo

| Tamanho da Janela (`Nwin`) | Efeito | Consequência |
|---------------------------|--------|--------------|
| **Pequena**               | Menos suavização da autocorrelação | `c[n]` fica mais ruidoso → mais difícil identificar um plateau de forma estável |
| **Grande**                | Maior suavização da autocorrelação | O plateau torna-se mais “achatado” → deteção fica mais lenta e menos reativa a transições |

### Limitações do Método de Deteção (OFDM Sync Short)

| Limitação | Descrição | Consequência |
|----------|------------|--------------|
| **Tamanho máximo do quadro** | O bloco encaminha apenas um número fixo de amostras após detetar o pré-âmbulo curto. | Apenas quadros até um certo tamanho podem ser decodificados; quadros maiores são truncados. |
| **Quadros próximos podem não ser detetados** | Se um segundo quadro chegar logo após o primeiro (ex.: **CTS** imediatamente após **RTS**), o bloco pode ainda estar a copiar o primeiro. | O segundo quadro pode **não ser detetado** porque o sistema não volta a procurar um novo plateau. |
| **Suscetível à afinação de parâmetros** | A deteção depende do *threshold* e do tamanho da janela (`Nwin`), que variam com SNR, ganho de RF e multipercurso. | *Threshold* mal ajustado → **falsos positivos** ou **quadros perdidos**. |
| **Método de deteção não ótimo** | A autocorrelação é eficiente mas menos precisa que *matched filtering*. | A deteção pode falhar em SNR baixo; *matched filtering* seria mais robusto, mas tem maior custo computacional. |
