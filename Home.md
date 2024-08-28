# COSE TTC

```mermaid
flowchart TD
    subgraph COSE TTC signer
        A(doc)
        B(h)
        H([hash])
        D(nonce)
        S([sign1])
        K[/sk_cose/]
        s(signature)
        subgraph phdr
            T(TST)
            ...
        end
        subgraph uhdr
            ...
        end
    end
    subgraph TSA
        t((t))
        k[/sk_tsa/]
        ts([timestamp])
    end

    k-->ts
    t-->ts
    D-->ts
    B-->ts
    A-->H
    H -->B
    ts-->T
    K-->S
    phdr-->S
    B-->S
    S-->s
    s-->COSE-TTC
    phdr-->COSE-TTC
    uhdr-->COSE-TTC
    B-->COSE-TTC
```
