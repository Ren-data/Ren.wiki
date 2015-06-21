#### Current Spec (ren-data.org)

Rough status. [OK] means I think there is general consensus.

    none!   [OK]
    logic!  [OK]
    binary! [OK, but not sure if base should always be required]

    tuple!  [ongoing discussion]

    number! 
        decimal!    [OK (Ren doesn't discern integer from decimal)]
        integer!    [OK (Ren doesn't discern integer from decimal)]
        money!      [TBD]
        percent!    [OK]
        INF         [OK]
        NaN         [OK]
        quantity    [TBD]
        
    any-word! 
        set-word! (name)    [OK]
        word!               [OK]

    point
        pair!       [ongoing discussion]

    any-date-time
        date!           [OK]
            TBD: d-mmm-yyyy format
        date-time       [OK]
        rel-date        [ongoing discussion]
        rel-date-time   [OK]
        time!           [rel-date-time, which could just be called time]

    series! 
        any-block! 
            block! paren! (list)    [OK]
            map! (map)              [ongoing discussion]
        any-string!
            string!                 [OK]
            tag!                    [TBD]
            implied-string          [TBD]
                email! 
                datatype! 
                file! 
                get-path! 
                get-word! 
                issue! 
                lit-path! 
                lit-word! 
                path! 
                refinement! 
                set-path! 
                url! 

#### TBD
    
    char! (could be supported syntax, and called a 'hinted string')
    quantity

#### Unsupported

    any-function! 
    any-type! 
    action! 
    bitset! 
    closure! 
    error! 
    event! 
    function! 
    hash! 
    image! (covered by binary and eventual construction syntax rules)
    library!
    list!
    native! 
    object! 
    op! 
    port! 
    routine! 
    struct! 
    symbol! 
    typeset! 
    unset! 
