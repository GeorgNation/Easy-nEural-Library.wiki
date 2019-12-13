# Class NetworkPCT_Simplified (simple percepteron)

## Example
    $neural = new NetworkPCT_Simplified;
    $neural->newNetwork (4, 5); 
    $neural->activateFunction (SEL_FUNCTION_LOGISTIC);
    
    $input  = array (1,0,1,0,1);
    $output = array (0,1,0,1,0);
    
    $neural->train (0, $input, $output, 15000);
    
    $input_test  = array (0,0,0,0,0);
    
    $result = $neural->solve (0, $input_test);

    var_dump ($result);