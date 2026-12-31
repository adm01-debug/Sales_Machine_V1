# Dependências por onda

> Gerado a partir do campo "Onda / ordem" de cada etapa. Seta = "só começa depois de". Borda grossa = etapa R3 (precisa do "sim" do dono). Borda tracejada = etapa de outra onda.

### Preparação (E001–E005)

```mermaid
flowchart LR
  E001
  E002
  E003
  E002 --> E004
  E004 --> E005
  class E004 r3
  classDef r3 stroke-width:3px
```

### Onda 1 (E006–E032)

```mermaid
flowchart LR
  E002:::fora --> E006
  E006 --> E007
  E002:::fora --> E008
  E007 --> E009
  E008 --> E009
  E005:::fora --> E010
  E003:::fora --> E011
  E010 --> E012
  E011 --> E012
  E012 --> E013
  E012 --> E014
  E013 --> E015
  E014 --> E015
  E003:::fora --> E016
  E016 --> E017
  E005:::fora --> E018
  E018 --> E019
  E019 --> E020
  E005:::fora --> E021
  E021 --> E022
  E022 --> E023
  E013 --> E024
  E023 --> E024
  E023 --> E025
  E023 --> E026
  E023 --> E027
  E022 --> E028
  E022 --> E029
  E024 --> E030
  E025 --> E030
  E026 --> E030
  E027 --> E030
  E003:::fora --> E031
  E007 --> E032
  E009 --> E032
  E015 --> E032
  E017 --> E032
  E019 --> E032
  E030 --> E032
  E031 --> E032
  class E007,E009,E020,E021,E022 r3
  classDef r3 stroke-width:3px
  classDef fora stroke-dasharray: 4 3
```

### Onda 2 (E033–E045)

```mermaid
flowchart LR
  E005:::fora --> E033
  E033 --> E034
  E003:::fora --> E035
  E005:::fora --> E036
  E003:::fora --> E037
  E037 --> E038
  E038 --> E039
  E039 --> E040
  E040 --> E041
  E005:::fora --> E042
  E042 --> E043
  E043 --> E044
  E034 --> E045
  E035 --> E045
  E036 --> E045
  E041 --> E045
  E044 --> E045
  class E043,E044 r3
  classDef r3 stroke-width:3px
  classDef fora stroke-dasharray: 4 3
```

### Onda 3 (E046–E070)

```mermaid
flowchart LR
  E005:::fora --> E046
  E009:::fora --> E047
  E046 --> E047
  E047 --> E048
  E003:::fora --> E049
  E049 --> E050
  E048 --> E051
  E050 --> E051
  E051 --> E052
  E052 --> E053
  E032:::fora --> E054
  E052 --> E054
  E054 --> E055
  E055 --> E056
  E052 --> E057
  E057 --> E058
  E003:::fora --> E059
  E059 --> E060
  E003:::fora --> E061
  E059 --> E062
  E061 --> E062
  E062 --> E063
  E003:::fora --> E064
  E015:::fora --> E065
  E036:::fora --> E065
  E065 --> E066
  E066 --> E067
  E030:::fora --> E068
  E067 --> E068
  E068 --> E069
  E053 --> E070
  E056 --> E070
  E058 --> E070
  E060 --> E070
  E063 --> E070
  E064 --> E070
  E069 --> E070
  class E047,E048,E050,E051,E052,E054,E056,E057,E058,E059,E061 r3
  classDef r3 stroke-width:3px
  classDef fora stroke-dasharray: 4 3
```

### Onda 4 (E071–E083)

```mermaid
flowchart LR
  E003:::fora --> E071
  E004:::fora --> E072
  E071 --> E072
  E003:::fora --> E073
  E073 --> E074
  E003:::fora --> E075
  E003:::fora --> E076
  E003:::fora --> E077
  E005:::fora --> E078
  E003:::fora --> E079
  E079 --> E080
  E007:::fora --> E081
  E038:::fora --> E082
  E072 --> E083
  E074 --> E083
  E075 --> E083
  E076 --> E083
  E077 --> E083
  E078 --> E083
  E080 --> E083
  E081 --> E083
  E082 --> E083
  classDef fora stroke-dasharray: 4 3
```

### Onda 5 (E084–E114)

```mermaid
flowchart LR
  E005:::fora --> E084
  E005:::fora --> E085
  E005:::fora --> E086
  E036:::fora --> E087
  E084 --> E087
  E067:::fora --> E088
  E087 --> E088
  E088 --> E089
  E013:::fora --> E090
  E056:::fora --> E090
  E086 --> E090
  E090 --> E091
  E086 --> E092
  E092 --> E093
  E005:::fora --> E094
  E094 --> E095
  E005:::fora --> E096
  E044:::fora --> E097
  E096 --> E097
  E084 --> E098
  E098 --> E099
  E098 --> E100
  E099 --> E101
  E100 --> E101
  E101 --> E102
  E102 --> E103
  E103 --> E104
  E003:::fora --> E105
  E105 --> E106
  E015:::fora --> E107
  E106 --> E107
  E067:::fora --> E108
  E107 --> E108
  E108 --> E109
  E004:::fora --> E110
  E007:::fora --> E111
  E053:::fora --> E111
  E110 --> E111
  E064:::fora --> E112
  E084 --> E112
  E085 --> E112
  E086 --> E112
  E089 --> E113
  E091 --> E113
  E093 --> E113
  E095 --> E113
  E097 --> E113
  E101 --> E113
  E112 --> E113
  E104 --> E114
  E109 --> E114
  E111 --> E114
  E113 --> E114
  class E087,E089,E090,E091,E092,E093,E094,E095,E096,E097,E098,E099,E100,E101,E110,E111,E112 r3
  classDef r3 stroke-width:3px
  classDef fora stroke-dasharray: 4 3
```

### Onda 6 (E115–E120)

```mermaid
flowchart LR
  E005:::fora --> E115
  E115 --> E116
  E116 --> E117
  E117 --> E118
  E012:::fora --> E119
  E118 --> E120
  E119 --> E120
  class E116,E117 r3
  classDef r3 stroke-width:3px
  classDef fora stroke-dasharray: 4 3
```

### Onda 7 (E121–E128)

```mermaid
flowchart LR
  E056:::fora --> E121
  E121 --> E122
  E122 --> E123
  E123 --> E124
  E124 --> E125
  E125 --> E126
  E005:::fora --> E127
  E126 --> E128
  E127 --> E128
  class E122,E123 r3
  classDef r3 stroke-width:3px
  classDef fora stroke-dasharray: 4 3
```

### Onda 8 (E129–E133)

```mermaid
flowchart LR
  E085:::fora --> E129
  E114:::fora --> E129
  E129 --> E130
  E130 --> E131
  E130 --> E132
  E131 --> E133
  E132 --> E133
  class E129,E130 r3
  classDef r3 stroke-width:3px
  classDef fora stroke-dasharray: 4 3
```

### Fechamento (E134–E143)

```mermaid
flowchart LR
  E003:::fora --> E134
  E003:::fora --> E135
  E005:::fora --> E135
  E003:::fora --> E136
  E084:::fora --> E137
  E046:::fora --> E138
  E046:::fora --> E139
  E134 --> E140
  E135 --> E140
  E136 --> E140
  E137 --> E140
  E138 --> E140
  E139 --> E140
  E140 --> E141
  E141 --> E142
  E142 --> E143
  classDef fora stroke-dasharray: 4 3
```
