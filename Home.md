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

# COSE CCT

```mermaid
flowchart TD
    subgraph COSE CTT signer
        D(nonce)
        A(doc)
        B(messageImprint)
        H([hash])
        S([Sign1])
        K[/sk_cose/]
        s(signature)
        subgraph phdr
            ...
        end
        subgraph uhdr
            TST(TST)
            other(...)
        end
    end
    subgraph TSA
        t((t))
        k[/sk_tsa/]
        ts([timestamp])
    end

    A-->S    
    phdr-->S
    K-->S

    S-->s

    s-->H
    H-->B

    B-->ts
    D-->ts
    t-->ts
    k-->ts
    
    ts-->TST

    A-->|payload|COSE-CTT
    s-->|signature|COSE-CTT
    phdr-->|phdr|COSE-CTT
    uhdr-->|uhdr|COSE-CTT
```
