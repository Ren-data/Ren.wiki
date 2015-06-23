    # Comparison to other formats
    
    Ren             Redbol      JSON            EDN         YAML
                                
    any-list        any-block            
     list                       
      []            []          []              []          []²
      ()            ()          -               ()          -
      #[]           #[]         -               -           -
     map                                            
      #()           #()         {}              {}          {}²
                                                            !!map {}¹
                                
    none            none        null            nil         null
                                
    logic                       
      true          true        true            true        true
      false         false       false           false       false
      yes           yes         -               -           !!bool yes¹
      no            no          -               -           !!bool no¹
      on            on          -               -           !!bool on¹
      off           off         -               -           !!bool off¹
    any-number      number            
      number        integer     number          integer     integer
                    decimal                     float       float
      money         money       -               -           -
      percent       percent     -               -           -
      INF           INF†        -               -           .inf
      NaN           NaN†        -               -           .NaN
      quantity      -           -               -           -
                                
    binary                      
      base-16       binary      -               -           -
      base-64       binary      -               -           !!binary ""¹
                                
    any-string                  
      impl-string               -               -           (to EOL)
                    lit-word
                    get-word
                    *-path
                    issue
                    email
                    url
                    file
                    datatype
                    refinement
      string        ""          ""              ""          ""
                                                            ''³
      ml-string     {}          -               ""          |²
      tag           <>          -               -           -
      escape (^)    ^           \               \           \
                                
    date-time                   
      abs-date      date        -               -           !!timestamp¹
      abs-date-time date        -               #inst¹      !!timestamp¹
      rel-date-time -           -               -           -
      rel-date      -           -               -           -
      (rel)time     time        -               -           -
                                
    tuplex                      
      tuple         tuple       -               -           -
      point         pair        -               -           -
                                
    name            set-word    -               keyword     -
    word            word        -               symbol      -
                                
    comment (;)     ;           -               ;           #
    
    
    ¹Extension - tagged element name
    ²Linebreak whitespace also required
    ³Escapes not supported
    †Red only
    ‡
