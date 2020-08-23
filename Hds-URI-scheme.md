# Hds URI scheme
## EBNF syntax
` hds_urn     = "hds:" hex_address ["?" params]`

 `hex_address  = base16+`

 `params       = param ["&" params]`

 `param        = amount_param`

 `amount_param = "amount=" digit+ [ "." digit* ]`

## Simplified syntax

`hds: <address> [?amount=<amount>]`

