# Comparison to other formats
    
    Ren             JSON            EDN         YAML
    
    any-list
     list
      []            []              []          []²
      ()            -               ()          -
      #[]           -               -           -
     map                                
      #()           {}              {}          {}²
                                                !!map {}¹
    
    none            null            nil         null
        
    logic
      true          true            true        true
      false         false           false       false
      yes           -               -           !!bool yes¹
      no            -               -           !!bool no¹
      on            -               -           !!bool on¹
      off           -               -           !!bool off¹
    any-number
      number        number          integer     integer
                                    float       float
      money         -               -           -
      percent       -               -           -
      INF           -               -           .inf
      NaN           -               -           .NaN
      quantity      -               -           -
       
    binary      
      base-16       -               -           -
      base-64       -               -           !!binary ""¹
      
    any-string
      impl-string   -               -           (to EOL)
      string        ""              ""          ""
                                                ''³
      ml-string     -               ""          |²
      tag           -               -           -
      escape (^)    \               \           \
    
    date-time   
      abs-date      -               -           !!timestamp¹
      abs-date-time -               #inst¹      !!timestamp¹
      rel-date-time -               -           -
      rel-date      -               -           -
      (rel)time     -               -           -
      
    tuplex
      tuple         -               -           -
      point         -               -           -
    
    name            -               keyword     -
    word            -               symbol      -
    
    comment (;)     -               ;           #
    
    
    ¹Extension - tagged element name
    ²Linebreak whitespace also required
    ³Escapes not supported
    †
    ‡
