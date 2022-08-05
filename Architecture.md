## Enemy state machine

Boxes represent states or methods; edges can be anything (else).

```mermaid
graph TB

IR[Idle/Running]
MT["move_to_target()"]
EA["enemy_attack()"]
WA[Waiting]
AT[Attacking]
RI["(return_to_idle())"]

IR --> MT
MT -- "(ArrivedEvent)" --> EA
EA -- 50% --> WA
EA -- 50% --> AT
WA --> RI
AT -- "(animation)" --> RI
RI --> IR

```
