    
    <?php
    
    require_once "vendor/autoload.php";
    
    $eventerra = new \Eventerra\Eventerra([
    	'aid' => '123',
    	'secret' => 'p@ssw0rd'
    ]);
    
    $orders = $eventerra->getAllOrders();
    
    print_r($orders);