# COSE TTC

```mermaid
flowchart TD
    subgraph COSE TTC signer
        A(doc)
        B(h)
        H([hash])
        D(nonce)
        S([sign])
        K[/sk_cose/]
        s(signature)
        subgraph phdr
            T(TST)
            ...
        end
    end
    subgraph TSA
        t((t))
        k[/sk_tsa/]
    end
    
    A-->H
    H -->B
    D-->TSA
    B-->TSA
    TSA-->T
    K-->S
    phdr-->S
    B-->S
    S-->s
    s-->COSE-TTC
    phdr-->COSE-TTC
    B-->COSE-TTC
```
