# COSE TTC

```mermaid
flowchart TD
    subgraph COSE TTC signer
        A(doc)
        B(h)
        H[hash]
        D(nonce)
        T(TST)
        S(sign)
        K((sk_cose))
    end
    A-->H
    H -->B
    subgraph TSA
        t((t))
        k((sk_tsa))
    end
    D-->TSA
    B-->TSA
    TSA-->T
    K-->S
    T-->S
    B-->S
    S-->COSE-TTC
```