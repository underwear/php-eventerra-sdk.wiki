    <?php
    
    // composer autoloader
    require_once "vendor/autoload.php";
    
    $eventerra = new \Eventerra\Eventerra([
    	'aid' => '123',
    	'secret' => 'pass!w0rd'
    ]);
      
    
    $tours = $eventerra->getTours();  
    
    print_r($tours);